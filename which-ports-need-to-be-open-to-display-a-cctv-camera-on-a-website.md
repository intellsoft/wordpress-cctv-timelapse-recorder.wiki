# چه پورت‌هایی برای نمایش دوربین مداربسته روی سایت باید باز باشند؟

				چه پورت‌هایی برای نمایش دوربین مداربسته روی سایت باید باز باشند؟					
								Estimated reading: 1 minute							
								98 views							
اگر می‌خواهید تصویر زنده دوربین مداربسته خود را روی وب‌سایت نمایش دهید، باید بدانید که پورت‌ها نقش اصلی را در این کار ایفا می‌کنند. پورت‌ها مثل دروازه‌های ارتباطی هستند که به کمک آن‌ها تصویر دوربین از طریق اینترنت به وب سایت وردپرسی شما منتقل می شود.
چرا باز کردن پورت مهم است؟
وقتی شما دوربین را به مودم یا شبکه داخلی متصل می‌کنید، تصاویر فقط در همان شبکه (LAN) قابل مشاهده هستند. اما اگر بخواهید تصویر را در هر جای دنیا ببینید یا روی سایت خود نمایش دهید، باید دسترسی خارجی ایجاد کنید. این دسترسی از طریق باز کردن پورت و تنظیم Port Forwarding روی مودم انجام می‌شود.
پورت‌های مورد نیاز برای نمایش دوربین مداربسته در وب سایت
پورت HTTP (معمولاً 80 یا 8080): برای دسترسی به تصویر زنده دوربین از طریق مرورگر.
برای استفاده از افزونه نمایش تصویر زنده دوربین مداربسته در وردپرس، باید پورت وب یا HTTP را فوروارد کنید.
مراحل پورت فوروارد دوربین مداربسته با پورت HTTP
برای اینکه تصویر دوربین روی اینترنت و سپس وب‌سایت نمایش داده شود، باید مراحل زیر را طی کنید:
1. ورود به تنظیمات مودم
ابتدا با وارد کردن IP مودم (مثلاً 192.168.1.1) وارد بخش تنظیمات شوید و با نام کاربری و رمز عبور خود وارد شوید.
2. پیدا کردن بخش Port Forwarding یا NAT
در بیشتر مودم‌ها بخشی با نام NAT یا Port Forwarding وجود دارد که مخصوص مدیریت پورت‌هاست.
3. افزودن قانون جدید (New Rule)
یک قانون جدید اضافه کنید و اطلاعات زیر را وارد کنید:
Service Name: یک نام دلخواه مثل CCTV_HTTP
Protocol: روی TCP یا Both تنظیم شود.
External Port: پورت بیرونی (مثلاً 8080).
Internal IP: آی‌پی داخلی دوربین (مثلاً 192.168.1.100).
Internal Port: همان پورت HTTP دوربین (معمولاً 80).
4. ذخیره و تست دسترسی
بعد از ذخیره تنظیمات، از اینترنت (خارج از شبکه داخلی) آی‌پی عمومی مودم + پورت تعریف‌شده را در مرورگر وارد کنید.مثال:
http:&#47;&#47;YourWANIP:8080
اگر همه چیز درست باشد، تصویر دوربین شما در مرورگر نمایش داده می‌شود.
نکته امنیتی مهم
باز کردن پورت‌ها دوربین شما را در معرض اینترنت قرار می‌دهد. پیشنهاد می‌شود:
رمز عبور پیش‌فرض دوربین را تغییر دهید.
از پورت‌های غیرمتعارف (مثلاً 8081 به جای 80) استفاده کنید.
								Still stuck?                                
									How can we help?                                
                 How can we help? 
                        <input type="text" class="form-control" value="" name="name"
                            id="name" placeholder="Name" required>
                        <input type="email" class="form-control" value=""
                               name="email" id="email" placeholder="Email"
                             required>
                        <input type="text" class="form-control" name="subject" id="subject"
                            placeholder="Subject" required>
                        <textarea name="message" id="massage"
                            placeholder="Message" required>
                            Send                        
								Was this page helpful?                                
                                    <a href="#" class="h_btn positive" data-id="3393" data-type="positive"
                                       title="No votes yet">
                                        Yes                                    
                                    <a href="#" class="h_btn negative red" data-id="3393" data-type="negative"
                                       title="No votes yet">
                                        No                                    

---
🔗 **منبع اصلی:**

👉 [https://intellsoft.ir/docs/live-cctv-camera-view-plugin-guide-for-website/which-ports-need-to-be-open-to-display-a-cctv-camera-on-a-website/](https://intellsoft.ir/docs/live-cctv-camera-view-plugin-guide-for-website/which-ports-need-to-be-open-to-display-a-cctv-camera-on-a-website/?utm_source=github_wiki&utm_medium=docs&utm_campaign=live_cctv)
