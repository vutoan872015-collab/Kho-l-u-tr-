KHO TIET MUC HOA PHUONG - V8

V8 keeps the V5 interface and local IndexedDB data. It adds Supabase email/password authentication, cloud sync for songs and performance lists, and private Storage upload/download for beat files.

DEPLOY
1. Keep a copy of the current GitHub repository before replacing files.
2. Upload the contents of this folder (index.html, projector.html, manifest.json, sw.js, icon-192.png) to the repository root on the main branch.
3. Open the GitHub Pages URL and wait for deployment.
4. On one device, create an account in the V8 cloud panel. Confirm the email if Supabase asks.
5. Sign in on both devices using the same account.
6. On the device that has the V5 backup, use Restore and select sao-luu-kho-tiet-muc 3.json. This imports the old songs, setlist and embedded beat files. Keep the original JSON file as a safety copy.
7. Wait until the cloud panel says Da dong bo. Then check the second device.

SECURITY
The frontend uses only the Supabase publishable key. Never put a secret/service_role key in this folder or GitHub.

NOTE
The V8 app expects the existing Supabase tables songs and performances and private Storage bucket beats with the RLS policies already configured for authenticated users.


V8: beat được tải lên Supabase Storage (bucket beats). Các thiết bị phải đăng nhập cùng tài khoản. Beat nằm trên đám mây sẽ có nút Phát beat ngay cả khi thiết bị đó chưa lưu bản offline. Cần kết nối Internet để tải beat từ đám mây.

Tính năng V8: mục Tập luyện hỗ trợ đánh dấu điểm A/B, lặp đoạn A–B và điều chỉnh tốc độ phát.


PHIEN BAN V9: Ho tro them beat video MP4/MOV/WebM. Muc Tap luyen chi hien video va co vong lap diem A-B; file am thanh MP3 van phat binh thuong, khong co vong lap A-B.
