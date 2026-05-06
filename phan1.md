Phần 1 – Vì sao bị “mất trí nhớ”?

Vấn đề không phải do code Java sai cú pháp, mà do đang dùng sai “nơi lưu trữ dữ liệu”.
Cụ thể:
Bạn lưu giỏ hàng vào:

request.setAttribute("myCart", cart);

Nhưng HttpServletRequest chỉ sống trong 1 request duy nhất.
-> Khi bạn gọi:
return "redirect:/checkout";

Thì chuyện gì xảy ra?
redirect = trình duyệt gửi 1 request mới hoàn toàn tới /checkout
Request mới này KHÔNG chứa dữ liệu của request cũ
→ request.getAttribute("myCart") ở /checkout luôn = null

- Kết luận ngắn gọn:

 Lỗi chính: dùng HttpServletRequest để lưu dữ liệu lâu dài
 Redirect làm tạo request mới → mất data
 Bản chất: Request scope không giữ state qua nhiều request