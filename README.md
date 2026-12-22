# Anh Lập Trình Knowledge

Website và MCP chỉ đọc cho kho tài liệu lập trình cộng đồng.

- [Kho Google Drive](https://drive.google.com/drive/folders/1UfWFODRvc_YkIxzcXAfuyLTK5z5KiukC)
- Website: thư mục `docs/`.
- MCP: thư mục `mcp/`.
- Plugin công khai: chưa phát hành; cần kết nối endpoint, kiểm thử thật và hoàn tất xét duyệt.

## GitHub Pages
Settings → Pages → Deploy from a branch → main → /docs → Save.

## Cloudflare Workers Free
1. Bật Google Drive API trong một dự án Google Cloud; tạo API key giới hạn cho API này.
2. Giữ Workers Free. Cài Node.js, chạy tại thư mục `mcp`:
   ```sh
   npx wrangler login
   npx wrangler deploy
   npx wrangler secret put GOOGLE_DRIVE_API_KEY
   ```
3. Nhập key vào Wrangler khi được hỏi, không đưa key lên GitHub hoặc chat.
4. Dùng URL Worker thực tế + /mcp; thử initialize, tools/list, list_documents, read_document.
5. Chạy kiểm thử mô phỏng: `node --test mcp/worker.test.mjs`.

Bản đầu hỗ trợ Google Docs và tệp UTF-8 TXT/Markdown/mã nguồn dạng text trực tiếp trong thư mục công khai; chưa hỗ trợ PDF, DOCX và cây thư mục con. Chỉ đọc; không thay đổi quyền chia sẻ. Trang chính sách, điều khoản là dự thảo chưa được chủ sở hữu xác nhận. Không dùng kho để lưu CV, bí mật, tài liệu không có quyền chia sẻ.
