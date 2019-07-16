# 0. Khởi đầu
## Giới thiệu
Đây là hướng dẫn làm plugin dành cho nhưng ông ko thích học Java trước. Đương nhiên là bạn sẽ được dạy
Java trong khi làm plugin luôn lul.

## Phần mềm
Có khá nhiều phần mềm để bắt đầu. Thường thì nhiều người sẽ chọn IntelIJ, nhưng lần này, chúng ta sẽ sử
dụng Eclipse.<br>
Link tải:<br>
- 32-bit: https://www.eclipse.org/downloads/packages/release/helios/sr1/eclipse-ide-java-developers
- 64-bit: https://www.eclipse.org/downloads/ xong tìm 64-bit

Ngoài ra, chúng ta cần 1 file jar Spigot. Ở đây chúng ta sẽ dùng 1.12.2.<br>
Link tải: https://getbukkit.org/get/Fpt2yFn7HRTrot5uE1b8NFWtpQlYITgK

## Hello world (lul)
Eclipse có giao diện khá dễ dùng, khá phù hợp với người mới bắt đầu.<br>
![Giao diện Eclipse lúc mới bắt đầu](https://cdn.discordapp.com/attachments/600608172323110913/600608960978092068/unknown.png)<br>
Mình khuyên nên bấm vào mục Tutorials để làm quen nhanh với Eclipse, tại nó có hướng dẫn trong IDE luôn<br>
Tiếp đến, chúng ta chọn cái đầu tiên. Có thể chọn cái thứ hai cũng được, nhưng mà cần phải tải thêm library bên ngoài<br>
![1](https://cdn.discordapp.com/attachments/600608172323110913/600609409051131914/unknown.png)<br>
Chúng ta sẽ có một cửa sổ hướng dẫn bên cạnh workspace (Bàn làm việc, chả hiểu sao lại dịch như vậy lul). Ở đó chỉ có mỗi tiếng Anh, nhưng [Google Dịch](https://www.google.com/search?q=translate&oq=translate&aqs=chrome..69i57j69i65l2j69i60l2j0.2705j0j7&sourceid=chrome&ie=UTF-8) sẽ tài trợ cho bạn lul<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600610491538210847/unknown.png)<br>
Nếu bạn hiểu thì làm theo hướng dẫn, còn nếu bạn không biết tiếng Anh hãy xem mục tiếp theo

## Tạo chương trình Hello world
Đầu tiên, chúng ta sẽ có một số cửa sổ nhỏ trong bàn làm việc:
- Package Explorer: Nơi này chứa project của bạn. Nó chứa cả file nữa.
- Task List: Nơi chứa những công việc mà bạn đã định sẵn.
- Outline: Hiện tất cả method và fields (cái này nói sau)
- Problems, Javadoc, Declaration: Tạm thời chúng ta không quan tâm đến, nhưng nó rất hữu ích cho sau này, nhất là Javadoc.

Bây giờ, chúng ta cần tạo 1 project riêng. Bấm chuột phải vào cửa sổ Package Explorer và chọn New > Java Project để tạo:<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600611949625081876/unknown.png)<br>
Một cửa sổ hiện ra. Bây giờ, bạn có thể đặt tên cho project theo ý của bạn. Do đây là chương trình Hello world, nên chúng ta chỉ cần đặt tên là Hello world thôi.<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600612284557164544/unknown.png)<br>
Tiếp đến, chúng ta có thể chọn vị trí mà project sẽ được lưu (đống code của bạn sẽ được lưu ở đâu ấy). ``Use default location`` nghĩa là sử dụng vị trí mặc định.<br>
Các phần khác hiện tại không liên quan, nên bạn cứ việc bấm ``Finish`` ở dưới cùng của cửa sổ để bắt đầu.<br>

Và chúng ta đã có ``Hello world`` trong Package Explorer!. Bấm vào mũi tên bên trải của ``Hello world`` và bạn sẽ thấy thư mục ``src`` cùng với JRE.<Br>
Tiếp đến, chúng ta sẽ bấm chuột phải vào ``src``, chọn New > Class.<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600613368100814868/unknown.png)<br>
Một cửa sổ sẽ mở ra:<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600613716697939968/unknown.png)<br>
- Source folder: Vị trí của code. Mình khuyên không nên thay đổi cái này.
- Package: Đường dẫn thư mục. Chúng được cách nhau bằng dấu ``.`` (chấm). VD: ``me.nahkd.test``
- Name: Tên class. Bạn có thể đặt tên theo ý bạn. Yêu cầu không có dấu cách hoặc dấu chấm. Tên thường được đặt với chữ in hoa đầu tiên. VD: ``HelloWorld``, còn ``helloWorld`` cũng được, nhưng sẽ hiện cảnh cáo.
- Modifiers: Chúng ta sẽ nói sau
- Superclass, Interfaces: Nói sau nốt
- Method stubs: Để cho chương trình có thể chạy được, chúng ta cần chọn cái đầu tiên (``public static void main(String[] args)``)

Sau khi xong, chúng ta bấm ``Finish``, lập tức sẽ xuất hiện cửa sổ soạn thảo:<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600615155474366484/unknown.png)<br>
Đoạn code mà chúng ta cần sẽ nằm trong ``{...}``, tức là chỗ có chứa ``// TODO Auto-generated method stub``<br>
Bạn có thể xóa dòng ``//...`` đi, vì nó không cần thiết. Cái mà chúng ta cần là đoạn code để hiện thị dòng chữ ``Hello world``<br>
```java
System.out.println("Hello world");
```
- System: Đây là class hệ thống
- System.out: Ở đây chúng ta sẽ in chữ ra màn hình (``out``)
- System.out.println: Đây là method, trong method này có chứa đoạn văn bản ``Hello world``. Tức là bạn đang yêu cầu hệ thống in ra dòng chữ ``Hello world``.

Sau khi bạn làm theo, chúng ta sẽ có:<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600616392605302794/unknown.png)<br>
Lưu ý: Bấm ``Ctrl + S`` đê lưu nhé! (lul)<br>

## Chạy chương trình
Trong Eclipse, chúng ta có nút chạy chương trình nằm ở trên cùng. Đó là nút có hình tam giác màu trắng, với nền là màu xanh lá: ![](https://cdn.discordapp.com/attachments/600608172323110913/600616868696293376/unknown.png)<br>
Sao, không tìm thấy à? Nó ở đây nek:<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600617007465103360/unknown.png)<br>
Bấm vào và nó sẽ mở thêm cửa sổ Console nằm ngay dưới cửa sổ soạn thảo:<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600617211215740928/unknown.png)<br>

Bây giờ, bạn có thể thực hiện lại, nhưng thay chữ ``Hello world`` thành tên của bạn và nó sẽ in đúng như vậy. Nhớ là để nó trong dấu ngoặc kép nha<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600617553232134144/unknown.png)