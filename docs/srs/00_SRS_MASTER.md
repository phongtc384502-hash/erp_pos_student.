# Tài liệu Đặc tả Yêu cầu Phần mềm (SRS)
## Hệ thống POS tích hợp Odoo 19.0 & AI Service (`erp_pos_student`)

**Phiên bản:** v1.1  
**Ngày cập nhật:** 28/12/2026  
**Sprint:** Sprint 2 (24/12/2026 – 30/12/2026)  
**Repository:** `erp_pos_student` (GitHub)

---

## Danh mục tài liệu
1. [Introduction & Overall Description (Mục 1–2)](./01_introduction_overall_description.md)
2. [Functional & Non-functional Requirements (Mục 3–4)](./02_functional_non_functional.md)
3. [External Interface & Data Requirements (Mục 5–6)](./03_interface_data_requirements.md)
4. [Business Rules, System Constraints & Risks (Mục 7, 8, 10)](./04_business_rules_constraints_risks.md)
5. [Use Case Diagram (PlantUML)](./diagrams/use_case_pos.puml)

---

## 9. Acceptance Criteria (AC)

| Mã AC | Liên kết FR | Điều kiện tiên quyết | Hành động (When) | Kết quả mong đợi (Then) |
| :--- | :--- | :--- | :--- | :--- |
| AC-01 | FR-01 | Đã xác thực, chưa mở ca | Nhập tiền đầu ca và bấm **Mở ca** | Tạo ca `OPEN`, gắn user & timestamp |
| AC-02 | FR-02 | Đang có ca `OPEN` | Bấm **Đóng ca**, nhập tiền thực đếm | Tính chênh lệch, khóa ca `CLOSED`, gửi báo cáo |
| AC-03 | FR-03 | Ca `OPEN`, có danh mục sản phẩm | Quét mã hoặc tìm kiếm SKU | Hiển thị đúng tên, giá, tồn kho tham chiếu (≤ 2s) |
| AC-04 | FR-04 | Đang có giỏ hàng | Thêm/sửa số lượng, áp mã/khuyến mãi | Tính lại subtotal, thuế, tổng tiền; nếu vượt ngưỡng thì chặn & gọi duyệt |
| AC-05 | FR-05 | Giỏ hàng hợp lệ, chọn thanh toán | Bấm **Thanh toán** khi Odoo online | Lưu đơn, in/xuất hóa đơn, trạng thái đồng bộ `SYNCED` |
| AC-06 | FR-05 | Odoo offline hoặc timeout | Bấm **Thanh toán** | Lưu hàng đợi `PENDING_SYNC` (có `idempotency_key`), không mất đơn |
| AC-07 | FR-06 | Có đơn `PENDING_SYNC` | Kết nối Odoo phục hồi | Job tự đồng bộ lại, cập nhật `SYNCED` hoặc ghi lỗi rõ ràng |
| AC-08 | FR-07 | Đơn đã thanh toán trong hạn | Yêu cầu hoàn trả/đổi đơn | Nếu vượt hạn mức thì yêu cầu Manager duyệt; cập nhật tồn/đối soát |
| AC-09 | FR-08 | Đang ở màn hình bán hàng | Bấm **Gợi ý AI** | Trả gợi ý trong SLA hoặc fallback không chặn luồng thanh toán |

---

## 11. Appendix (Phụ lục)

### 11.1. Bảng thuật ngữ & chữ viết tắt
* **POS (Point of Sale):** Hệ thống điểm bán hàng tại quầy trên nền Odoo 19.0.
* **Odoo ERP (v19.0):** Hệ thống quản trị nguồn lực doanh nghiệp quản lý danh mục, tồn kho, đơn hàng, hóa đơn.
* **AI Service:** Dịch vụ trí tuệ nhân tạo hỗ trợ đề xuất/gợi ý sản phẩm cho thu ngân.
* **RBAC (Role-Based Access Control):** Kiểm soát truy cập dựa trên vai trò (`Cashier`, `Manager`, `Admin`).
* **SRS (Software Requirements Specification):** Tài liệu đặc tả yêu cầu phần mềm.
* **AC (Acceptance Criteria):** Tiêu chí nghiệm thu.
* **SLA (Service Level Agreement):** Cam kết mức độ dịch vụ (thời gian phản hồi, uptime, timeout).
* **Idempotency Key:** Khóa duy nhất gắn với mỗi đơn hàng nhằm chống ghi nhận trùng khi retry đồng bộ.

### 11.2. Tài liệu tham khảo
* Repository mã nguồn dự án: `erp_pos_student` (GitHub).
* Tài liệu Odoo 19.0 Developer & POS Documentation.
* Bảng công việc Jira Sprint 2 (24/12 – 30/12/2026): `POS-68`, `POS-69`, `POS-70`, `POS-83`, `POS-84`.

### 11.3. Lịch sử phiên bản tài liệu
| Phiên bản | Ngày | Người thực hiện | Nội dung thay đổi |
| :--- | :--- | :--- | :--- |
| v1.0 | 28/12/2026 | Nhóm dự án | Khởi tạo khung SRS tổng hợp và bản nháp Use Case Diagram |
| v1.1 | 28/12/2026 | Nhóm dự án | Cập nhật thông số Odoo 19.0, Docker, Python, Jira Sprint 2 và tách file theo Pull Request |
