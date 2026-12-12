# Biên bản rà bằng chứng và QA · Vũ Văn Chủ

**Ngày:** 12/12/2026 · **Phạm vi:** memo mục 2; dashboard mục 2 và mục 5 cột A2. Codex thực hiện rà theo yêu cầu của Chủ, đối chiếu nguồn gốc và tính lại; đây chưa phải xác nhận duyệt độc lập của Chủ trên pull request.

## 1. Chi phí Day 23

Tính độc lập theo giả định đề bài: 17 × (90 + 14) = **1.768 giờ**; 1.768 × 45.000 = **79.560.000 đồng**; cộng 4.400.000 đồng mô hình và hạ tầng = **83.960.000 đồng**, làm tròn **84 triệu đồng**. Giả định là một người trực trong 90 ngày và thêm một người trong 14 ngày; đây là trần chi phí vận hành theo phương án đã giảm nhân sự, không gồm lương kỹ sư. Con số cũ 16,5 triệu tính theo phút duyệt nên bỏ sót chi phí giờ trực; hai con số không dùng cùng phương án nhân sự. [Nhật ký Day 23](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/main/ngay-23/AI_SUPPORT_LOG.md), [commit sửa](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/commit/9a5fab5).

## 2. Đếm điểm sửa

- **Day 23:** ba dòng cuối nhật ký ghi hai nhóm vấn đề tự soi và 9 góp ý được nhận. Tuy nhiên dòng xử lý còn ghi riêng 4 thay đổi bảng điểm: công sức việc 1 và 2, tự tin việc 5, độ phủ việc 7; các thay đổi làm đổi thứ hạng ưu tiên. [Bảng so sánh gốc](https://github.com/DaoHuyPJ/K5-Track1-Day23-2A202603642-DaoQuangHuy-AI-Product-Roadmap/blob/9a5fab5/ngay-23/1-danh-sach-viec.md). Chưa rõ bốn thay đổi có trùng 9 góp ý hoặc được loại theo quy tắc nào, và việc gộp hai nhóm tự soi cần cùng đơn vị đếm. **Chặn:** đề nghị Huy cùng Anh lập ánh xạ từng thay đổi với định nghĩa M3, làm rõ trùng/loại rồi tính lại; tạm coi 11 và tổng 13 là số sơ bộ, chưa xác nhận chính xác. Không tự cộng 4 khi chưa phân biệt trùng lặp.
- **Day 24:** [commit ecedf5b](https://github.com/DaoHuyPJ/K5-Track1-Day24-2A202603642-DaoQuangHuy-AI-Product-Economics/commit/ecedf5b) đổi 6 thành 3 tháng ở nhiều chỗ nhưng là một quyết định, đồng thời sửa luật xử lý, bỏ điều kiện hai văn phòng lớn hủy gói: đếm **2** là hợp lý theo hai vấn đề trong diff slide. Commit còn thay tệp bảng tính nhị phân nên kết luận này giới hạn ở diff slide; cần kiểm thêm bảng tính nếu nhóm muốn khẳng định đủ mọi thay đổi.

## 3. A2 và giới hạn chứng cứ

Đối chiếu số giữa các tệp chỉ cho thấy nhất quán, không chứng minh giả định đủ; kiểm độc lập giờ trực giúp phát hiện 16,5 triệu bỏ sót chi phí. Đây là lời giải thích phù hợp với ca Day 23, chưa chứng minh đầy đủ nguyên nhân gốc. Nhật ký cũng ghi lần tự soi theo 8 câu rubric và tìm được hai nhóm vấn đề khác, vì vậy câu memo “Bước tự kiểm chỉ xem các tệp có khớp nhau không” quá tuyệt đối. **Nên sửa:** nêu lần đối chiếu và tự soi đã diễn ra nhưng không tính lại độc lập chi phí trực.

## 4. M2 và việc tiếp theo

Git không ghi trao đổi ngoài repo; 0/3 là số lab **không có dấu vết** rà trước mốc xong theo quy ước, không chứng minh không hề có trao đổi. Biên bản Vỹ đã ghi xác nhận về Day 25; riêng thực tế Day 23 ngoài Git vẫn chờ Chủ xác nhận. Việc đo M1/M4 trên 3 lab, mỗi lab 20 nhận định, hạn 19/12/2026 là việc được giao sau lab, **chưa thực hiện**; không điền kết quả giả. Cần Chủ đọc lại biên bản, xác nhận ký ức cá nhân và trực tiếp quyết định việc duyệt PR sau khi các góp ý chặn được xử lý.
