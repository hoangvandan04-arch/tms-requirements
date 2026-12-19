
# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## 1. Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (Upfront Planning + Agile/Scrum)

## 2. Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
- **NEED:** Nhu cầu của stakeholder.
- **FEAT:** Tính năng của hệ thống.
- **UC:** Ca sử dụng.
- **SUPL:** Yêu cầu phi chức năng.

### Trạng thái yêu cầu

| Trạng thái | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có Acceptance Criteria |
| In Development | Developer đang lập trình |
| In Review | QA đang kiểm thử |
| Done | Đã hoàn thành và merge |

## 3. Traceability
- Mỗi UC liên kết đến FEAT và NEED tương ứng.
- Mỗi FEAT liên kết đến NEED mà nó phục vụ.
- Mỗi Pull Request phải tham chiếu ít nhất một Issue.

## 4. Công cụ sử dụng
- GitHub Issues: Quản lý yêu cầu.
- GitHub Projects: Theo dõi tiến độ.
- GitHub Labels: Phân loại và ưu tiên yêu cầu.

## 5. Traceability Matrix

Bảng dưới đây thể hiện mối liên kết giữa các yêu cầu NEED, FEAT, UC và SUPL trong dự án TMS.

| NEED | FEAT | UC / CR liên quan | SUPL liên quan | Trạng thái |
|---|---|---|---|---|
| NEED-01 (#2) | FEAT-01 (#1) | UC-DK-01 (#11) | SUPL-P-01 (#12) | Done |

### Mô tả liên kết

- **NEED-01:** Sinh viên cần đăng ký môn học trực tuyến thuận tiện.
- **FEAT-01:** Đăng ký môn học trực tuyến.
- **UC-DK-01:** Sinh viên đăng ký môn học.
- **SUPL-P-01:** Hiệu năng - phản hồi ≤ 2s với 5.000 CCU.

### Kết luận

Các yêu cầu được liên kết để hỗ trợ truy vết từ nhu cầu ban đầu đến tính năng, Use Case và yêu cầu phi chức năng liên quan.

### Liên kết tài liệu

- [Traceability Matrix - Wiki](https://github.com/hoangvandan04-arch/tms-requirements/wiki/Traceability-Matrix-%E2%80%90-TMS)
- [GitHub Actions](https://github.com/hoangvandan04-arch/tms-requirements/actions)
- [GitHub Project Board](https://github.com/users/hoangvandan04-arch/projects/1)
- [Issue Templates](https://github.com/hoangvandan04-arch/tms-requirements/tree/main/.github/ISSUE_TEMPLATE)
