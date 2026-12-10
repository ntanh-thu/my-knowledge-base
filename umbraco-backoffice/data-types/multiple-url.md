# Link Picker / Multi URL Picker

- Content

Chọn một Content Node trong Umbraco, ví dụ Home, About, Events.

Umbraco tạo link trỏ đến trang được chọn. URL được quản lý theo nội dung, không cần nhập thủ công.

- Media

Chọn một Media Item, ví dụ file PDF hoặc tài liệu trong Media Library.

Link sẽ trỏ đến URL của Media Item đó.

- Manual

Tự nhập URL, ví dụ https://example.com, /events hoặc một đường dẫn bên ngoài.

Phù hợp với những URL không trỏ đến Content Node hay Media Item trong Umbraco.

#### Data structure trả về
Theo Umbraco documentation, Multi URL Picker trả về Link hoặc IEnumerable<Link>, tùy cấu hình Maximum number of items. Nếu Max = 1 thì trả về một Link, không phải collection. 
Umbraco Documentation+1


Trong C#, model Link có những thông tin quan trọng:
Property	Ý nghĩa
Name	Title của link
Url	URL đích
Target	_self, _blank...
Type	Content, Media hoặc External
Udi	Định danh của Content hoặc Media được chọn

A. Source = Content
Ví dụ chọn trang Events trong Umbraco.
{
  "name": "Events",
  "target": "_self",
  "type": "Content",
  "url": "/events/",
  "udi": "umb://document/..."
}


B. Source = Media
Ví dụ chọn một file PDF trong Media Library.
{
  "name": "Event Guide",
  "target": "_blank",
  "type": "Media",
  "url": "/media/event-guide.pdf",
  "udi": "umb://media/..."
}


C. Source = Manual
Ví dụ nhập đường dẫn website bên ngoài.
{
  "name": "Partner Website",
  "target": "_blank",
  "type": "External",
  "url": "https://example.com",
  "udi": null
}


Đây là JSON minh họa cho các giá trị của Link, không phải cam kết về JSON lưu trữ nội bộ của Umbraco. Cấu trúc này được minh họa trong tài liệu chính thức. 
Umbraco Documentation