# 1. Bắt đầu với Spigot
Bạn sẽ được làm 1 plugin, mà hình như bạn không biết Java đúng không owo

## Bắt đầu
Đầu tiên, chúng ta cần tạo 1 project. Cách tạo đã có trong phần trước (là phần 0. dok)<br>
Trong phần này, mình sẽ đặt tên là ``TutorialPlugin``

Tiếp theo, chúng ta cần thư viện của Spigot để có thể làm được plugin, đơn giản là để cho trình biên dịch biết được bạn đang làm plugin.<br>
### 1. Tạo thư viện với ``User Library``
Đây là tính năng hay của Eclipse, nằm giúp cho người dùng không phải mò file jar. Chúng ta sẽ bấm chuột phải vào project > Build Path > Add libraries...<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600620480269123605/unknown.png)<br>
Tiếp theo, chúng ta chọn ``User Library`` và bấm ``Next``<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600620596287504394/unknown.png)<br>
Chọn ``User Libraries...``<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600620773052514314/unknown.png)<br>
Một cửa sổ khác lại mở. Chúng ta chọn ``New`` để thêm thư viện<br>
Tiếp đến, chúng ta cần đặt tên cho nó. Vì chúng ta cần thư viện Spigot 1.12.2, nên chúng ta đặt là ``Spigot 1.12.2``<br>
- System Library: Thư viện hệ thống, tức là cho phép sử dụng thư viện này ở các project khác. Bạn nên bật cái này lên.<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600621510193053706/unknown.png)<br>
Do mình đã tạo sẵn nên nó sẽ báo là thư viện đã có.<br>

Sau khi tạo xong, bạn cần cấp cho nó file jar để sử dụng. Bấm vào ``Spigot 1.12.2 [system library]``, xong bấm vào ``Add External JARs...`` để thêm file jar. Chỗ này chắc các bạn hiểu rồi.<br.
Sau khi thêm file jar vào thư viện, bấm ``Apply and Close``<br>
Chúng ta lại trở về cửa sổ cũ. Vi chúng ta đã có thư viện ``Spigot 1.12.2`` (vừa tạo xong) nên chúng ta bấm chọn ``Spigot 1.12.2`` (cái ô checkbox). Sau đó bấm ``Finish``<br>

#### Làm sao để thêm thư viện sau khi đã thêm lần đâu?
Các lần tiếp theo rất đơn giản. Chúng ta cũng bấm chuột phải vào project > Build Path > Add Libraries... > User Libraries > Next, nhưng thay vì thêm thì chúng ta đã có sẵn ``Spigot 1.12.2``, lúc đó bạn chỉ cần bấm chọn xong rồi bấm ``Finish``<br>

## Giới thiệu sơ qua về cách Java hoạt động
Lưu ý: Đừng bỏ chỗ này pls<br>

Các đoạn code mà bạn tạo nên sẽ được nằm trong ``package``, mỗi package chứa các ``package`` con hoặc ``class``. ``class`` chính là nơi bạn dựng lên code ``Hello world``, còn ``package`` là để cho hệ thống biết ``class`` đó nằm ở đâu.<br>
## Tạo 1 package
Sau khi chúng ta biết được ``package`` để làm gì, chúng ta sẽ tạo 1 ``package``. Chuột phải vào ``src`` (nằm trong project của bạn) > New > Package và nhập tên package. Trong phần 0., mình đã nói rằng package đươc cách nhau bằng dấu chấm.<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600624090725875728/unknown.png)<br>
Bạn có thể đặt tên package như thế nào cũng được, miễn là không đặt sai cách. Nếu sai, bạn sẽ không thể tạo ``package``.<br>
Sau đó bạn bấm ``Finish``, ngay lập tức sẽ xuất hiện 1 mục trong project:<br>
![](https://cdn.discordapp.com/attachments/600608172323110913/600624508486811664/unknown.png)<br>
``package`` giống như thư mục vậy, nó có thể chứa tài liệu hoặc code của bạn.<br>

## Tạo 1 class
Tiếp đến, chúng ta cần 1 class để nó hoạt động. Chuột phải vào package mà bạn vừa tạo, sau đó tạo 1 class (New > Class). Bạn vẫn có thể đặt tên theo ý bạn, nhưng lần này, nó không phải là chương trình, nên bạn không cần ``public static void main(String[] args)``.<br>

### Class là gì? Superclass là gì?
Class khi dịch ra tiếng Việt có nghĩa là lớp. Mỗi một lớp có một đặc điểm khác nhau.<br>
Ví dụ: Lớp người có ngôn ngữ, còn lớp động vật có khả năng săn mồi.<br>

Superclass là lớp cha. Nó chứa những đặc điểm mà các lớp tương tự khác phải có.<br>
Ví dụ: Lớp người gồm 2 lớp con là Trai và Gái. Cả 2 đều có đặc điểm giống người, nhưng một trong hai sẽ có đặc điểm khác thường.<br>

### Để cho plugin chạy cần thừa hưởng tính chất của class nào?
Đó chính là ``JavaPlugin``. Các plugins đều có những tính chất y hệt ``JavaPlugin``, do đó mà Spigot/Bukkit mới có thể làm cho plugin của bạn hoạt động.

## Làm cho class của bạn thừa hưởng tính chất của ``JavaPlugin``
unfinished