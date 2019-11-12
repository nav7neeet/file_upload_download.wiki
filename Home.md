**Notes (/test1)**
1. xss3, xss3.hell, xss3.pdf are all the same file with content: `<html><script>alert('X_s_S')</script></html>`

2. xss3 and xss3.hell show XSS only in IE and Edge because of content sniffing. Absence of file extension and unknown file extension in second case provoke IE and Edge to sniff `<html>` tag and treat it as HTML content resulting in XSS issue.
![XSS](https://github.com/nav7neeet/file_upload_download/blob/master/screenshots/test1_xss_content_sniffing.png)

<br>
3. xss3.pdf does not result in XSS because it has valid file extension .pdf.
IE or Edge does not attempt to guess its content because of valid file extension .pdf.

![No XSS](https://github.com/nav7neeet/file_upload_download/blob/master/screenshots/test1_no_xss_pdf_extension.png)

<br>
4. xss4 has XSS payload but it does not exhibit XSS issue. Because it has file signature (Magic Bytes) of PDF. Hence the browser treats it as PDF rather than HTML.
However if the XSS payload is moved to line#8, the browser again treats it as HTML and it shows XSS issue. Open the file in text editor to see the location of XSS payload.

![No XSS](https://github.com/nav7neeet/file_upload_download/blob/master/screenshots/test1_no_xss_file_signature.png)
<br><br>

**Notes (/test2)**
 1. xss3 and xss3.hell do not show XSS in IE or Edge. Response header `[X-Content-Type-Options'] = 'nosniff'` is present.
![No sniff](https://github.com/nav7neeet/file_upload_download/blob/master/screenshots/test2_sniffing_disabled.png)
<br><br>

**Notes (/test3)**
 1. xss3.pdf shows XSS issue in Chrome and FireFox although the file type is PDF. Because the application explicitly sets the content type to
 `['Content-Type'] = 'text/html; charset=utf-8'`. Because of this content type Chrome and FireFox treat it as HTML content rather than PDF resulting in XSS issue.

![Wrong content type](https://github.com/nav7neeet/file_upload_download/blob/master/screenshots/test3_xss_worng_content_type.png)

