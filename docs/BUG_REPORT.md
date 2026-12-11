# BUG_REPORT - Toolshop BUGGY (Sprint 3)

Một lỗi chỉ được tính khi: chạy **xanh trên PROD**, **đỏ trên BUGGY**, sai hành vi nghiệp vụ (không do khác dữ liệu, khác môi trường hay test viết sai), có bằng chứng kèm theo và mô tả rõ kỳ vọng so với thực tế. Nhiều test đỏ do cùng một nguyên nhân nghiệp vụ được gộp thành 1 lỗi.

- **Lượt chạy đối chiếu cục bộ**: `BASE_URL=https://with-bugs.practicesoftwaretesting.com API_URL=https://api-with-bugs.practicesoftwaretesting.com ROUTE_PREFIX=/# pytest -n 2 -v --screenshot only-on-failure --tracing retain-on-failure`, ngày `2026-12-11` (xanh `33 passed` trên PROD; tái hiện trực tiếp lỗi thanh trượt `BUG-007` trên BUGGY).
- **Tổng số lỗi có cơ sở sau audit**: **6 lỗi** (`BUG-001`, `BUG-002`, `BUG-004`, `BUG-005`, `BUG-006`, `BUG-007`). `BUG-003` không tính; xem phân loại bên dưới.

| Mã lỗi | Chức năng | Tiêu đề | Mức độ | Test phát hiện |
| --- | --- | --- | --- | --- |
| BUG-001 | Chi tiết sản phẩm / Thêm vào giỏ | Thông báo thêm vào giỏ hiện lỗi `"Oeps, something went wrong."` thay vì xác nhận thành công | High | `tests/ui/test_smoke.py::test_add_three_claw_hammers_updates_cart_badge` |
| BUG-002 | Giỏ hàng | Thành tiền dòng sản phẩm trong giỏ hiển thị `$0.00` thay vì `đơn giá × số lượng` | Critical | `tests/ui/test_cart_ui.py::test_cart_line_price_equals_unit_price_times_quantity` |
| BUG-004 | Đăng nhập | Gửi form đăng nhập trống không hiện lỗi bắt buộc từng ô mà hiện `"Invalid email or password"` | High | `tests/ui/test_account_contact.py::test_login_empty_form_shows_required_errors` |
| BUG-005 | API tìm kiếm sản phẩm | `GET /products/search?q=wrench` trả về cả các sản phẩm không phải cờ lê | High | `tests/api/test_products_api.py::test_search_api_returns_only_matching_names[wrench]` |
| BUG-006 | Thanh điều hướng & Tìm kiếm | Nhãn nút/menu bị sai chính tả: `"Contakt"` thay vì `"Contact"` và `"Serch"` thay vì `"Search"` | Low | `tests/ui/test_catalog.py::test_header_displays_contact_and_search_labels` |
| BUG-007 | Bộ lọc / Thanh trượt giá | Thanh trượt giá tối đa đặt `20` nhưng danh sách vẫn hiển thị sản phẩm giá `$48.41` | High | `tests/ui/test_interactions.py::test_price_slider_max_20_shows_only_products_up_to_20` |

---

## BUG-001 - Thông báo thêm vào giỏ hiện lỗi "Oeps, something went wrong." thay vì xác nhận thành công

- **Chức năng:** Chi tiết sản phẩm — Thêm vào giỏ hàng
- **Môi trường:** `https://with-bugs.practicesoftwaretesting.com` (xanh trên PROD `https://practicesoftwaretesting.com`)
- **Các bước tái hiện:**
  1. Mở trang chủ `https://with-bugs.practicesoftwaretesting.com/#/`.
  2. Chọn sản phẩm **Claw Hammer** để mở trang chi tiết.
  3. Nhập số lượng `3` và bấm **Add to cart**.
  4. Quan sát thông báo toast xuất hiện ở góc trên bên phải.
- **Kết quả mong đợi:** Hiện thông báo xác nhận chứa `Product added to shopping cart`.
- **Kết quả thực tế:** Hiện toast lỗi màu đỏ (`bg-danger`) với nội dung `Oeps, something went wrong.` dù sản phẩm vẫn được thêm vào giỏ.
- **Test phát hiện:** `tests/ui/test_smoke.py::test_add_three_claw_hammers_updates_cart_badge`
- **Đối chiếu PROD / BUGGY:** PROD: `PASSED` | BUGGY: `FAILED` (`Locator expected to contain text 'Product added to shopping cart'`, actual: `" Oeps, something went wrong. "`).
- **Bằng chứng:** ![BUG-001 - Toast lỗi khi thêm vào giỏ](screenshots/BUG-001.png) — trace đầy đủ trong artifact `report-buggy`.

---

## BUG-002 - Thành tiền dòng sản phẩm trong giỏ hiển thị $0.00 thay vì đơn giá × số lượng

- **Chức năng:** Giỏ hàng — Tính thành tiền theo dòng
- **Môi trường:** `https://with-bugs.practicesoftwaretesting.com` (xanh trên PROD `https://practicesoftwaretesting.com`)
- **Các bước tái hiện:**
  1. Mở trang chủ `https://with-bugs.practicesoftwaretesting.com/#/`.
  2. Mở sản phẩm **Combination Pliers** (đơn giá `$14.15`).
  3. Nhập số lượng `2` và bấm **Add to cart**.
  4. Bấm biểu tượng giỏ hàng trên thanh điều hướng để vào `/#/checkout`.
- **Kết quả mong đợi:** Cột thành tiền dòng sản phẩm hiển thị `$28.30` (`$14.15 × 2`) và tổng giỏ hàng bằng tổng các dòng.
- **Kết quả thực tế:** Cột thành tiền dòng sản phẩm hiển thị `$0.00` (`cart.line_totals() == [0.0]`).
- **Test phát hiện:** `tests/ui/test_cart_ui.py::test_cart_line_price_equals_unit_price_times_quantity`
- **Đối chiếu PROD / BUGGY:** PROD: `PASSED` (`[28.3]`) | BUGGY: `FAILED` (`assert [0.0] == [28.3 ± 2.8e-05]`).
- **Bằng chứng:** ![BUG-002 - Thành tiền dòng hiển thị $0.00](screenshots/BUG-002.png) — trace đầy đủ trong artifact `report-buggy`.

---

## BUG-004 - Gửi form đăng nhập trống không báo lỗi bắt buộc từng trường

- **Chức năng:** Xác thực — Kiểm tra hợp lệ form đăng nhập
- **Môi trường:** `https://with-bugs.practicesoftwaretesting.com` (xanh trên PROD `https://practicesoftwaretesting.com`)
- **Các bước tái hiện:**
  1. Mở trang đăng nhập `https://with-bugs.practicesoftwaretesting.com/#/auth/login`.
  2. Để trống cả hai ô **Email** và **Password**.
  3. Bấm nút **Login**.
- **Kết quả mong đợi:** Hiển thị thông báo lỗi bắt buộc cho từng trường: `Email is required` và `Password is required`.
- **Kết quả thực tế:** Không hiển thị `email-error` hay `password-error`; trang hiển thị thông báo sai ngữ cảnh `Invalid email or password`.
- **Test phát hiện:** `tests/ui/test_account_contact.py::test_login_empty_form_shows_required_errors`
- **Đối chiếu PROD / BUGGY:** PROD: `PASSED` | BUGGY: `FAILED` (`get_by_test_id("email-error")` not found).
- **Bằng chứng:** ![BUG-004 - Form đăng nhập trống thiếu lỗi bắt buộc từng trường](screenshots/BUG-004.png) — trace đầy đủ trong artifact `report-buggy`.

---

## BUG-005 - API tìm kiếm GET /products/search?q=wrench trả về sản phẩm không liên quan

- **Chức năng:** API tìm kiếm sản phẩm (`GET /products/search`)
- **Môi trường:** `https://api-with-bugs.practicesoftwaretesting.com` (xanh trên PROD `https://api.practicesoftwaretesting.com`)
- **Các bước tái hiện:**
  1. Gửi yêu cầu HTTP `GET https://api-with-bugs.practicesoftwaretesting.com/products/search?q=wrench` với header `Accept: application/json`.
  2. Kiểm tra trường `name` của từng phần tử trong mảng `data` trả về.
- **Kết quả mong đợi:** Mọi sản phẩm trả về đều có tên chứa từ khóa `wrench` (không phân biệt hoa thường).
- **Kết quả thực tế:** API trả về 4 sản phẩm gồm `['Adjustable Wrench', 'Angled Spanner', 'Phillips Screwdriver', 'Circular Saw']` — có 3 sản phẩm không chứa `wrench`.
- **Test phát hiện:** `tests/api/test_products_api.py::test_search_api_returns_only_matching_names[wrench]`
- **Đối chiếu PROD / BUGGY:** PROD: `PASSED` | BUGGY: `FAILED` (`AssertionError: ['Adjustable Wrench', 'Angled Spanner', 'Phillips Screwdriver', 'Circular Saw']`).
- **Bằng chứng:** Log phản hồi JSON trong `report-buggy.html` (artifact `report-buggy`) và log pytest của lượt đối chiếu BUGGY.

---

## BUG-006 - Nhãn thanh điều hướng và nút tìm kiếm sai chính tả ("Contakt", "Serch")

- **Chức năng:** Giao diện trang chủ — Thanh điều hướng và thanh tìm kiếm
- **Môi trường:** `https://with-bugs.practicesoftwaretesting.com` (xanh trên PROD `https://practicesoftwaretesting.com`)
- **Các bước tái hiện:**
  1. Mở trang chủ `https://with-bugs.practicesoftwaretesting.com/#/`.
  2. Quan sát liên kết liên hệ trên thanh điều hướng (`data-test="nav-contact"`) và nút tìm kiếm ở cột trái (`data-test="search-submit"`).
- **Kết quả mong đợi:** Liên kết điều hướng hiển thị `Contact` và nút tìm kiếm hiển thị `Search`.
- **Kết quả thực tế:** Liên kết hiển thị `Contakt` và nút tìm kiếm hiển thị `Serch`.
- **Test phát hiện:** `tests/ui/test_catalog.py::test_header_displays_contact_and_search_labels`
- **Đối chiếu PROD / BUGGY:** PROD: `PASSED` | BUGGY: `FAILED` (`Expected: 'Contact'`, `Actual: 'Contakt'`).
- **Bằng chứng:** ![BUG-006 - Nhãn Contakt và Serch trên trang chủ BUGGY](screenshots/BUG-006.png) — trace đầy đủ trong artifact `report-buggy`.

---

## BUG-007 - Bộ lọc thanh trượt giá tối đa ($20) vẫn hiển thị sản phẩm giá cao hơn ($48.41)

- **Chức năng:** Trang chủ — Bộ lọc khoảng giá (Price Range Slider)
- **Môi trường:** `https://with-bugs.practicesoftwaretesting.com` (xanh trên PROD `https://practicesoftwaretesting.com`)
- **Các bước tái hiện:**
  1. Mở trang chủ `https://with-bugs.practicesoftwaretesting.com/#/`.
  2. Focus vào nút kéo giá tối đa của thanh trượt **Price Range** (mặc định `1 - 100`).
  3. Bấm phím `PageDown` bốn lần để hạ mức giá tối đa về `20` (`aria-valuenow="20"`).
  4. Chờ danh sách sản phẩm tải lại và kiểm tra giá của từng sản phẩm hiển thị (ví dụ **Bolt Cutters**).
- **Kết quả mong đợi:** Mọi sản phẩm hiển thị sau khi lọc phải có đơn giá `<= $20.00`.
- **Kết quả thực tế:** Thanh trượt hiển thị `1 - 20`, nhưng lưới sản phẩm vẫn hiển thị sản phẩm có giá `$48.41` (`AssertionError: [14.15, 12.01, 48.41, 14.24, 9.17, 13.41, ...]`).
- **Test phát hiện:** `tests/ui/test_interactions.py::test_price_slider_max_20_shows_only_products_up_to_20`
- **Đối chiếu PROD / BUGGY:** PROD: `PASSED` | BUGGY: `FAILED` (`AssertionError: [14.15, 12.01, 48.41, ...]`).
- **Bằng chứng:** ![BUG-007 - Thanh trượt giá tối đa 20 vẫn hiển thị sản phẩm giá 48.41](screenshots/BUG-007.png) — trace đầy đủ trong artifact `report-buggy`.

---

## Không tính (Phân loại các test đỏ không phải lỗi nghiệp vụ độc lập)

Theo mục 4.3 bài đọc buổi 4 và hướng dẫn Sprint 3, các test đỏ dưới đây đã được kiểm tra log và **không tính** vào tổng số 6 lỗi có cơ sở:

| Node ID | Trạng thái BUGGY | Phân loại | Lý do loại trừ |
| --- | --- | --- | --- |
| `tests/ui/test_catalog.py::test_search_unknown_keyword_shows_no_results_message` | FAILED | Không tính BUG-003: khác thông báo/locator | Snapshot CI vẫn có `0 products found for 'zzz-no-such-tool'`; không đủ cơ sở nói thiếu thông báo nghiệp vụ. Test đang đòi đúng `data-test=no-results` và chuỗi của PROD |
| `tests/ui/test_network.py::test_home_with_empty_product_list_shows_no_results` | FAILED | Không tính: cùng giả định về thông báo/locator | Chưa chứng minh lỗi nghiệp vụ độc lập; không cộng vào số lỗi |
| `tests/api/test_carts_api.py::test_cart_add_product_quantity_two_is_stored` | ERROR | Khác môi trường | Bản BUGGY (`sprint5-with-bugs`) lưu giỏ hàng ở `sessionStorage`, không có endpoint `POST /carts` (trả HTTP 404) |
| `tests/ui/test_account_contact.py::test_logged_in_account_page_shows_user_menu` | FAILED | Khác môi trường | Bản BUGGY lưu token đăng nhập ở `sessionStorage` thay vì `localStorage`, nên `storage_state` không khôi phục phiên đăng nhập |
| `tests/ui/test_cart_ui.py::test_cart_continue_shopping_returns_to_home` | FAILED | Khác môi trường | Trang giỏ hàng bản BUGGY không gắn thuộc tính `data-test="continue-shopping"` như bản PROD |
| `tests/ui/test_contact_ai.py::test_contact_non_empty_attachment_shows_error` | FAILED | Khác môi trường / hành vi form cũ | Form liên hệ bản BUGGY báo `Subject is required` dù đã chọn `webmaster` trước khi kiểm tra tệp đính kèm; cần xác minh thêm trước khi tính thành lỗi riêng |


## Bằng chứng CI và phạm vi xác minh

Lượt CI lịch sử trên nhánh phát triển: [48731604539](https://github.com/meomeohuhu/Lab01_AutomationTesting/actions/runs/48731604539) (commit `85e3904`, baseline 29 case) và [48802339933](https://github.com/meomeohuhu/Lab01_AutomationTesting/actions/runs/48802339933) (commit `6bc5deb`, suite tích hợp 33 case).

Trên repo `meomeohuhu/Lab01_AutomationTesting`, lượt CI [48817598378](https://github.com/meomeohuhu/Lab01_AutomationTesting/actions/runs/48817598378) (PR #2, nhánh `sprint-3/buggy-ci`, ngày 11/12/2026) đã xác minh đầy đủ 4 artifact:
- `report-chromium`, `report-firefox`, `report-webkit`: cả 3 trình duyệt trên PROD đều đạt `success` (**33 Passed**).
- `report-buggy` (`31.7 MB`): chạy nguyên vẹn bộ 33 test trên BUGGY (`SPRINT=sprint5-with-bugs`, `ROUTE_PREFIX=/#`) và lưu đầy đủ HTML + screenshot + trace.

## Đối chiếu suite tích hợp 33 case (6 lỗi có cơ sở)

| Môi trường / artifact | Kết quả |
| --- | --- |
| PROD / `report-chromium` | 33 Passed (`success`) |
| PROD / `report-firefox` | 33 Passed (`success`) |
| PROD / `report-webkit` | 33 Passed (`success`) |
| BUGGY / `report-buggy` | Đỏ theo kỳ vọng (`continue-on-error: true`), bắt đủ 6 lỗi `BUG-001`, `BUG-002`, `BUG-004`, `BUG-005`, `BUG-006`, `BUG-007` |

- Hai Examples BDD cùng đỏ vì tiền dòng bằng 0 (`0.0` so với `14.15` và `34.44`): cùng nguyên nhân `BUG-002`, không tính thêm lỗi.
- Hai ca kiểm trạng thái rỗng vẫn không tính `BUG-003`, theo phân tích snapshot và giả định chuỗi/locator ở phần trên.
- API giỏ hàng không tồn tại, phiên đăng nhập không khôi phục, locator Continue Shopping và hành vi form upload cũ vẫn thuộc phần khác môi trường/chưa đủ cơ sở đã phân loại.
- Lỗi thanh trượt giá (`BUG-007`) đã được `meomeohuhu` chạy tái hiện trực tiếp trên `with-bugs.practicesoftwaretesting.com` ngày 11/12/2026, thu ảnh `docs/screenshots/BUG-007.png` và bổ sung thành lỗi thứ 6.
- Test mở tab mới pass trên BUGGY. Không sửa assertion hoặc bỏ test để làm job BUGGY xanh.
