(Firefox was used for illustration, but you should be able to do it on other modern desktop browsers too)

1. In a browser, sign into Patreon, then hit F12 to bring up the Developer Tools.
   - Choose the Network tab.
   - Select XHR filter.
   - Enter 'posts' in the Filter box.
2. On a creator's page, click on the 'Posts' tab.

![image](https://github.com/user-attachments/assets/bc717458-da18-4b77-aa0b-a7eacd982e10)

3. Click on one of the entries starting with 'posts' that appear in the Developer Tools.
4. Scroll down in the **Headers** tab until you see **Cookie** under **Request Headers**.
5. Right-click on the value of Cookie and select Copy Value.
6. The cookie has been placed in your clipboard and is valid until you sign out or Patreon expires it. Do not reveal the cookie to anyone!

![image](https://github.com/patrickkfkan/patreon-dl/assets/55383971/32fd978e-5163-4931-a9e7-87bf4a4de31d)
