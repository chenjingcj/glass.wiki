using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Text.RegularExpressions;
using NeedIndex.Utility.Extensions;

namespace NeedIndex.Common
{
    public class PulicClass
    {
        /// <summary>
        /// 非法字符
        /// </summary>
        private static string[] filters = { "script", "frame", "form", "javascript", "vbscript", "insert", "style", "object", "import", "iframe", "frameset", "html" };
        /// <summary>
        /// 搜索关键字收录，是否包含滤特殊字符(script|frame|form|meta|behavior|style)
        /// </summary>
        /// <param name="SearchKeyword"></param>
        /// <returns></returns>
        public static bool IsfilterSpecial(string SearchKeyword)
        {
            if (SearchKeyword.IsNullOrEmpty()) return false;
            SearchKeyword = SearchKeyword.ToLower();
            ///搜索的内容
            SearchKeyword = SearchKeyword.Replace(" ", "").Replace(",", "").Replace("，", "").Replace("。", "").Replace("\"", "").Replace(">", "");

            foreach (var item in filters)
            {
                if (new Regex(item, RegexOptions.IgnoreCase).IsMatch(SearchKeyword))
                {
                    return true;
                }
            }
            return false;
        }
        #region 过滤联系方式
        /// <summary>
        /// 过滤联系方式替换成超链接
        /// </summary>
        /// <param name="info">文本内容</param>
        /// <param name="SubDomains">公司域名</param>
        /// <returns></returns>
        public static string RemovePhone(string info, string SubDomains)
        {
            if (string.IsNullOrEmpty(info))
            {
                return info;
            }
            Regex regphone = new Regex(@"((\+?0?86-)?(\d{3,4}-)\d{7,8})|((\d{3}[-|—])(\d{3}[-|—])\d{4})");
            Regex regmobile = new Regex(@"(（0）)?1[3|4|5|7|8][0-9]{1}([-|\s])?[0-9]{4}([-|\s])?[0-9]{4}");
            if (!regphone.IsMatch(info) && !regmobile.IsMatch(info))
            {
                return info;
            }
            //原始匹配项
            MatchCollection originImgs = new Regex(@"(?is)<img[^>]*?(?:src|background)=(['""]?)(?<src>[^'"">]+)\1[^>]*>").Matches(info);
            MatchCollection originA = new Regex(@"(?is)<a(?:(?!href=).)*href=(['""]?)(?<url>[^""\s>]*)\1[^>]*>(?<text>(?:(?!</?a\b).)*)</a>").Matches(info);

            //替换手机号和电话号码
            if (regmobile.IsMatch(info))
            {
                info = regmobile.Replace(info, "");
            }
            if (regphone.IsMatch(info))
            {
                info = regphone.Replace(info, "");
            }
            //新匹配项
            MatchCollection newImgs = new Regex(@"(?is)<img[^>]*?(?:src|background)=(['""]?)(?<src>[^'"">]+)\1[^>]*>").Matches(info);
            MatchCollection newA = new Regex(@"(?is)<a(?:(?!href=).)*href=(['""]?)(?<url>[^""\s>]*)\1[^>]*>(?<text>(?:(?!</?a\b).)*)</a>").Matches(info);
            //还原匹配项
            try
            {
                for (int i = 0; i < originImgs.Count; i++)
                {
                    string url = originImgs[i].Groups["src"].Value;
                    if (regmobile.IsMatch(url) || regphone.IsMatch(url))
                    {
                        info = info.Replace(newImgs[i].Groups["src"].Value, url);
                    }
                }
                for (int i = 0; i < originA.Count; i++)
                {
                    string url = originA[i].Groups["url"].Value;
                    if (regmobile.IsMatch(url) || regphone.IsMatch(url))
                    {
                        info = info.Replace(newA[i].Groups["url"].Value, url);
                    }
                }
            }
            catch { return info; }
            // info = info.Replace("占位符@!", "<a href=\"" + Domain.GetCompanyShopUrl(SubDomains, "contact.html") + "\" target=\"_blank\" class=\"blue\">联系方式</a>");
            return info;
        }
        #endregion
        /// <summary>
        /// 过滤电话号码文本，不包含A标签
        /// </summary>
        /// <param name="content">文本信息</param>
        /// <returns></returns>
        public static string RemovePhone(string content)
        {
            string info = content;
            Regex reimg = new Regex(@"(<img ([^>]*?)>)");//img标签
            Regex rea = new Regex(@"(<a ([^>]*?)>)");//a标签
            if (reimg.IsMatch(info))
            {
                MatchCollection mc = reimg.Matches(info);
                string str = "!@";//占位符
                info = reimg.Replace(info, str);
                Regex regex1 = new Regex(@"(\+?0?86-)?(\d{3,4}-)?\d{6,12}");//电话号码
                Regex regex = new Regex(@"(\+?0?0?86-)?0?1[345678]\d{9}");//手机号码
                if (regex.IsMatch(info))
                    info = regex.Replace(info, "");

                if (regex1.IsMatch(info))
                    info = regex1.Replace(info, "");
                mc.ForEach<Match>(a =>
                {
                    int cp = info.IndexOf(str);
                    StringBuilder _builder = new StringBuilder(info);
                    _builder.Remove(cp, str.Length);
                    _builder.Insert(cp, a.Value);
                    info = _builder.ToString();
                });
            }
            else
            {
                Regex regex1 = new Regex(@"(\+?0?86-)?(\d{3,4}-)?\d{6,12}");//电话号码
                Regex regex = new Regex(@"(\+?0?0?86-)?0?1[345678]\d{9}");//手机号码
                if (regex.IsMatch(info))
                    info = regex.Replace(info, "");

                if (regex1.IsMatch(info))
                    info = regex1.Replace(info, "");
            }
            return info;
        }

        /// <summary>
        /// 验证搜索关键字
        /// </summary>
        /// <param name="keyword"></param>
        /// <returns></returns>
        public static string IsSecurity(string keyword)
        {
            return !string.IsNullOrEmpty(keyword) ? Regex.Replace(keyword, @"[^\w\u4e00-\u9fa5\w-w\.]", "") : "";
        }
        /// <summary>
        /// 验证搜索的关键字是否存在url   【你妹的】www.baidu.com =>【你妹的】  并且 out true
        /// </summary>
        /// <param name="keyword">搜索关键字</param>
        /// <param name="isUrl"></param>
        /// <returns></returns>
        public static string IsSecurityUrl(string keyword, out bool isUrl)
        {
            isUrl = false;
            string result = string.Empty;
            Regex regex = new Regex(@"((http|https)\://)?([a-zA-Z0-9\.\-]+(\:[a-zA-Z0-9\.&%\$\-]+)*@)*((25[0-5]|2[0-4][0-9]|[0-1]{1}[0-9]{2}|[1-9]{1}[0-9]{1}|[1-9])\.(25[0-5]|2[0-4][0-9]|[0-1]{1}[0-9]{2}|[1-9]{1}[0-9]{1}|[1-9]|0)\.(25[0-5]|2[0-4][0-9]|[0-1]{1}[0-9]{2}|[1-9]{1}[0-9]{1}|[1-9]|0)\.(25[0-5]|2[0-4][0-9]|[0-1]{1}[0-9]{2}|[1-9]{1}[0-9]{1}|[0-9])|localhost|([a-zA-Z0-9\-]+\.)*[a-zA-Z0-9\-]+\.(com|edu|gov|int|mil|net|org|biz|arpa|info|name|pro|aero|coop|museum|[a-zA-Z]{1,10}))(\:[0-9]+)*(/($|[a-zA-Z0-9\.\,\?\'\\\+&%\$#\=~_\-]+))*");
            if (!string.IsNullOrEmpty(keyword))
            {
                result = regex.Replace(keyword, "");
                isUrl = regex.IsMatch(keyword);
            }
            return result;
        }

        #region 字符高亮提示
        /// <summary>
        /// 字符高亮提示
        /// </summary>
        /// <param name="s">被替换字符串，数据源</param>
        /// <param name="key">替换字符</param>
        /// <returns></returns>
        public static string ChangeKeyWord(string s, string key)
        {
            if (string.IsNullOrEmpty(s) || string.IsNullOrEmpty(key))
            {
                return s;
            }
            return s.Replace(key, "<span style='color:red'>" + key + "</span>");
        }
        #endregion

        /// <summary>
        /// 取出HTML但是p标签保留
        /// </summary>
        /// <param name="htmlStr"></param>
        /// <param name="subcount">要截取的数量</param>
        /// <returns></returns>
        public static string RemoveHtmlRarring_P(string htmlStr, int? subcount = 500)
        {
            string resultStr = "";
            if (!string.IsNullOrEmpty(htmlStr))
            {
                string reg = @"<(?!p|(\/p)>)[^>]+>";
                htmlStr = Regex.Replace(htmlStr, reg, "", RegexOptions.None);
                htmlStr = Regex.Replace(htmlStr, @"<p[^>]*>", "", RegexOptions.None).Replace("</p>", "<br />").Replace("&nbsp;", "");
                resultStr = subcount != null ? htmlStr.SubstringByChar(subcount.Value) : htmlStr;
                int TotalLenght = htmlStr.Length;//总长度
                int star = htmlStr.LastIndexOf('<');
                int end = htmlStr.LastIndexOf('>');
                resultStr = "&nbsp;&nbsp;&nbsp;&nbsp;" + resultStr;
                if (star < end)//说明标签式完整的
                {
                    int sub = htmlStr.LastIndexOf("<");
                    resultStr = htmlStr.Substring(0, sub);
                }
                resultStr.Replace("<br />", "<br />&nbsp;&nbsp;&nbsp;&nbsp;");
            }
            return resultStr;
        }
    }
}
