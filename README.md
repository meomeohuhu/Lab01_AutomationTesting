# Toolshop Automation Testing

[![CI](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/workflows/ci.yml)

Dự án kiểm thử tự động cho ứng dụng web và API **Toolshop** (Practice Software Testing)
sử dụng Python 3.12, pytest và Playwright, áp dụng Page Object Model (POM), kiểm thử API,
chặn/giả lập mạng (`page.route()`), data-driven (`parametrize`), CI đa trình duyệt
(Chromium, Firefox, WebKit) và chạy hồi quy tự động trên bản BUGGY để phát hiện lỗi nghiệp vụ.

- **Báo cáo lỗi BUGGY (5 lỗi đủ cơ sở)**: [docs/BUG_REPORT.md](docs/BUG_REPORT.md)

## Phân công công việc

| Thành viên GitHub | Vai trò | Phạm vi phụ trách thực tế | Trạng thái |
| --- | --- | --- | --- |
| `letrungviet2005` | Chủ repo / QA Lead | Khởi tạo khung POM, smoke test Sprint 1, bộ API/route/UI Sprint 2, job BUGGY trong CI, báo cáo lỗi `docs/BUG_REPORT.md`, quy trình 2 commit AI và hoàn thiện README | Đã triển khai & mở PR |
| `meomeohuhu` | Collaborator (Write) | Review PR, kiểm tra quy ước POM/assertion, xác nhận tái hiện lỗi thủ công và chuẩn bị vấn đáp | Quyền Write xác minh ngày 11/12/2026; chưa có review |
| `DinhDuong1610` | Collaborator (Write) | Review PR, kiểm tra kết quả CI/artifact và chuẩn bị vấn đáp | Quyền Write xác minh ngày 11/12/2026; chưa có review |

## Báo cáo Sprint 1

Mục tiêu: áp dụng Page Object Model (POM) để triển khai bộ smoke test cho
Toolshop bằng Python, pytest và Playwright. URL môi trường được cấu hình qua
`.env`; mỗi test dùng một browser context riêng để tách trạng thái giỏ hàng.

### Thành viên và quyền truy cập

Trạng thái được kiểm tra qua GitHub ngày 11/12/2026:

| Tài khoản GitHub | Vai trò / quyền | Trạng thái đã xác minh |
| --- | --- | --- |
| `letrungviet2005` | Chủ repo, quản trị | Có quyền quản trị repo |
| `meomeohuhu` | Collaborator, Write | Đã chấp nhận lời mời; quyền Write được xác minh ngày 11/12/2026 |
| `DinhDuong1610` | Collaborator, Write | Đã chấp nhận lời mời; quyền Write được xác minh ngày 11/12/2026 |

Repo nhóm: [Lab01_AutomationTesting](https://github.com/letrungviet2005/Lab01_AutomationTesting),
chế độ Public. Kiểm tra lời mời tại [Settings → Collaborators](https://github.com/letrungviet2005/Lab01_AutomationTesting/settings/access).

### Cấu trúc bộ kiểm thử

```text
pages/
  base_page.py
  home_page.py
  product_page.py
  cart_page.py
  login_page.py
  contact_page.py
  account_page.py
tests/ui/test_smoke.py
conftest.py
pytest.ini
requirements.txt
.env.example
```

- `pages/`: locator và thao tác giao diện của từng trang. `BasePage` chứa phần
  dùng chung như điều hướng, badge giỏ hàng và toast; các trang khác kế thừa lớp này.
- `tests/ui/test_smoke.py`: bốn kịch bản smoke; gọi Page Object và dùng assertion
  kiểm tra kết quả. Mỗi test có marker `smoke`, `ui` và docstring mô tả mục tiêu,
  điều kiện, kết quả mong đợi.
- `conftest.py`: đọc `.env`, cung cấp fixture và URL môi trường, cấu hình thuộc tính
  `data-test` cho Playwright và thời gian chờ assertion.
- `pytest.ini`: khai báo marker và tùy chọn pytest; bật kiểm tra marker hợp lệ.
- `requirements.txt`: phiên bản thư viện; `.env.example`: mẫu cấu hình môi trường.

### Page Object Model trong repo

Test mô tả kịch bản và kết quả mong đợi; Page Object giữ locator và thao tác với
giao diện. Khi locator thay đổi, cập nhật lớp trang tương ứng trong `pages/`.
Page Object không chứa assertion; không dùng chờ cố định trong test hoặc lớp trang.
Các hành động trả về Page Object để có thể gọi nối tiếp.

Ví dụ từ `test_add_three_claw_hammers_updates_cart_badge`:

```python
product = HomePage(page).open().open_product("Claw Hammer")
expect(product.name).to_have_text("Claw Hammer")
product.add_to_cart(quantity=3)
expect(product.toast).to_contain_text("Product added to shopping cart")
expect(product.cart_quantity).to_have_text("3")
```

`HomePage.open_product()` mở sản phẩm và trả về `ProductPage`.
`ProductPage.add_to_cart()` thao tác số lượng và nút thêm vào giỏ;
test kiểm tra đúng tên sản phẩm, thông báo thành công và badge bằng `3`.

### Bốn kịch bản smoke

Các hàm test nằm trong [tests/ui/test_smoke.py](tests/ui/test_smoke.py).

| Kịch bản / hàm test | Thao tác chính | Kết quả mong đợi theo code |
| --- | --- | --- |
| Tìm kiếm — `test_search_pliers_shows_only_matching_products` | Mở trang chủ, tìm `pliers`, chờ tìm kiếm hoàn tất | Caption chứa `pliers`; kết quả không rỗng; mọi tên sản phẩm đều chứa `pliers`, không phân biệt hoa thường |
| Thêm vào giỏ — `test_add_three_claw_hammers_updates_cart_badge` | Mở `Claw Hammer`, thêm số lượng `3` | Tên đúng `Claw Hammer`; toast chứa `Product added to shopping cart`; badge giỏ hàng hiện `3` |
| Đăng nhập sai — `test_login_nonexistent_email_shows_error` | Đăng nhập bằng email không tồn tại `nobody-here@example.com` và mật khẩu thử nghiệm | Hiện `Invalid email or password`; URL vẫn kết thúc bằng `/auth/login` |
| Liên hệ trống — `test_empty_contact_form_shows_required_errors` | Mở Contact, không điền trường nào, bấm Send | Hiện cả `Subject is required` và `Message is required` |

Test đăng nhập sai dùng email thử nghiệm không tồn tại, tránh khóa tài khoản dùng
chung của lớp.

### Cài đặt và chạy kiểm thử

Yêu cầu Python 3.12 và Git. Trên Windows PowerShell, tại thư mục gốc repo:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
Copy-Item .env.example .env
```

Đặt `BASE_URL`, `API_URL` và `ROUTE_PREFIX` trong `.env` theo môi trường cần chạy.
Biến môi trường trong terminal được ưu tiên. Không commit `.env`.

```powershell
pytest --collect-only -m smoke
pytest -m smoke
```

Nếu không kích hoạt môi trường ảo, có thể chạy trực tiếp:

```powershell
.\.venv\Scripts\pytest.exe -m smoke
```

Kết quả chạy thực tế ngày 11/12/2026 trên Windows, Python 3.12.10, pytest 9.2.0,
Playwright 1.64.1, Chromium, môi trường Toolshop PROD
(`BASE_URL=https://practicesoftwaretesting.com`):

```text
pytest -m smoke
collected 4 items
tests\ui\test_smoke.py ....                                              [100%]
4 passed in 12.21s
```

### Quy trình làm việc nhóm

- Phát triển trên nhánh `sprint-1/smoke-tests`, push thay đổi và cập nhật
  [PR #1](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/1) vào `main`.
- Quy tắc bảo vệ `main` đã được xác minh: bắt buộc Pull Request và ít nhất một
  lượt Approve; áp dụng cả với quản trị viên. Approval cũ bị hủy khi có commit mới.
- Một thành viên khác trực tiếp đọc thay đổi và bấm Approve sau commit cuối.
  Chỉ merge khi đã có approval hợp lệ và GitHub cho phép merge.
- Trang PR #1 là nơi xem trạng thái review và merge hiện tại.

### Bài thực hành cá nhân buổi 1

Repo riêng: [letrungviet2005/toolshop-practice](https://github.com/letrungviet2005/toolshop-practice).
Repo này chứa bài thực hành buổi 1, tách khỏi bốn smoke test của repo nhóm.
Lệnh chạy tại thư mục gốc repo cá nhân:

```powershell
pytest tests/buoi1
```

Kết quả chạy thực tế ngày 11/12/2026 trên mã nguồn đã push tại commit
[`c1e9bf5`](https://github.com/letrungviet2005/toolshop-practice/commit/c1e9bf5b0678bde1e16325c13f252c6e63e4205a),
cùng môi trường Windows, Python 3.12.10 và Chromium:

```text
pytest tests/buoi1
collected 13 items
tests\buoi1\test_b1_pom.py .........                                     [ 69%]
tests\buoi1\test_b1_spaghetti.py ....                                    [100%]
13 passed in 44.71s
```

**`13 passed` là kết quả bài thực hành buổi 1 trong repo cá nhân**: 9 trường hợp
POM và 4 test mẫu, khác với `4 passed` của bộ smoke trong repo nhóm.
Lượt chạy đầu sau khi push có 4 lỗi timeout và 9 test pass; kiểm tra riêng
`/status` của API cũng bị timeout. Sau khi API phản hồi HTTP 200 trở lại, chạy lại
toàn bộ được kết quả trên mà không sửa mã hoặc assertion. Các bộ test dùng site
PROD công cộng nên cần kiểm tra kết nối khi gặp timeout.

---

## Sprint 2 – Nửa đầu

Mục tiêu: bổ sung bộ kiểm thử API với Playwright `APIRequestContext` (không dùng
thư viện `requests`), kiểm thử chặn/giả lập mạng bằng `page.route()`, kiểm thử
data-driven với `@pytest.mark.parametrize`, tổ chức fixture theo nhiều scope kèm
tái sử dụng phiên đăng nhập `storage_state`, đánh dấu marker và mở rộng đủ 12 hàm
kiểm thử giao diện (13 test case) phủ đủ 6 nhóm chức năng của Toolshop.

### 1. Bộ kiểm thử API (`tests/api/`)

Toàn bộ test API dùng fixture `api` (`APIRequestContext`), không so tổng sản phẩm
cố định; test ghi dữ liệu tạo tài khoản và giỏ hàng riêng cho từng lượt chạy.
Tổng cộng: **7 hàm test / 11 test case** được pytest thu thập với `-m api`.

| Hàm test | File | Phương thức & endpoint | Tình huống | Assertion chính |
| --- | --- | --- | --- | --- |
| `test_status_returns_toolshop` | `tests/api/test_products_api.py` | `GET /status` | Kiểm tra dịch vụ hoạt động (`smoke`, `api`) | `status == 200`, `app_name == "Toolshop"` |
| `test_products_first_page_has_pagination_and_product_shape` | `tests/api/test_products_api.py` | `GET /products?page=1` | Kiểm tra hợp đồng JSON và cấu trúc sản phẩm | Có đủ các khóa `current_page`, `data`, `per_page`, `total`, `last_page`; `0 < len(data) <= per_page`; mỗi sản phẩm có `id` (`str`/`int`), `name` không rỗng, `price > 0` |
| `test_search_api_returns_only_matching_names` | `tests/api/test_products_api.py` | `GET /products/search?q=...` | Tìm kiếm theo 4 từ khóa đọc từ JSON (`pliers`, `hammer`, `saw`, `wrench`) | `status == 200`, danh sách không rỗng, mọi tên sản phẩm đều chứa từ khóa tương ứng |
| `test_protected_or_missing_resource_returns_4xx` | `tests/api/test_products_api.py` | `GET /users/me`, `GET /products/does-not-exist` | Xử lý lỗi 4xx khi chưa có token hoặc tài nguyên không tồn tại | Trả về `401` với `/users/me` và `404` với sản phẩm không tồn tại |
| `test_register_empty_body_returns_422_with_field_errors` | `tests/api/test_users_api.py` | `POST /users/register` | Gửi payload rỗng để kiểm tra xác thực phía máy chủ | `status == 422`, JSON trả về chứa lỗi cho `email` và `password` |
| `test_users_me_with_token_returns_own_profile` | `tests/api/test_users_api.py` | `GET /users/me` (Bearer token) | Gọi endpoint cần xác thực bằng token của Toolshop từ `auth_headers` | `status == 200`, trường `email` khớp `test_user["email"]` |
| `test_cart_add_product_quantity_two_is_stored` | `tests/api/test_carts_api.py` | `POST /carts`, `POST /carts/{id}`, `GET /carts/{id}` | Tạo giỏ hàng mới bằng fixture `new_cart`, thêm sản phẩm số lượng 2 và đọc lại | `POST /carts` trả `201`; `POST /carts/{id}` thành công; `GET /carts/{id}` có đúng 1 mục với `quantity == 2` và đúng `product_id` |

### 2. Hai test `page.route()` (`tests/ui/test_network.py`)

Cả hai test đều đăng ký `page.route()` trước khi gọi `HomePage(page).open()`:

| Hàm test | Cơ chế `page.route()` | Cách kiểm tra giao diện |
| --- | --- | --- |
| `test_home_without_images_still_lists_products` | Chặn các yêu cầu ảnh (`.png`, `.jpg`, `.jpeg`, `.webp`, `.avif`, `.svg`) bằng `route.abort()` và lưu URL đã chặn | Xác nhận `home.product_names.first` vẫn hiển thị và danh sách URL bị chặn không rỗng |
| `test_home_with_empty_product_list_shows_no_results` | Giả lập endpoint danh sách sản phẩm (`PRODUCT_LIST`) trả HTTP 200 với JSON rỗng (`EMPTY_PAGE`) bằng `route.fulfill()` | Xác nhận `home.no_results` hiển thị đúng `"There are no products found."` và `home.product_names` có số lượng bằng `0` |

### 3. Kiểm thử data-driven với `@pytest.mark.parametrize`

- `test_search_api_returns_only_matching_names` (`tests/api/test_products_api.py`): đọc trực tiếp từ file dữ liệu [data/search_keywords.json](data/search_keywords.json) với 4 từ khóa (`pliers`, `hammer`, `saw`, `wrench`) → **4 case**.
- `test_protected_or_missing_resource_returns_4xx` (`tests/api/test_products_api.py`): tham số hóa cặp `(path, expected)` với ID dễ đọc (`unauthorized-profile-401`, `missing-product-404`) → **2 case**.
- Ngoài ra, ở tầng UI có thêm `test_sort_by_price_orders_products` (`tests/ui/test_catalog.py`) tham số hóa hai chiều sắp xếp `price,asc` và `price,desc` → **2 case**.

### 4. Fixture, tái sử dụng `storage_state` và marker

- **Scope của fixture** (`conftest.py` và `tests/api/test_carts_api.py`):
  - `session`: `base_url`, `api_url`, `configure_playwright`, `api`, `test_user`, `auth_token`, `auth_headers`, `auth_state`.
  - `function`: `logged_in_page` (mỗi test nhận một browser context mới gắn sẵn phiên đăng nhập), `new_cart` (tạo giỏ hàng mới riêng cho test API giỏ hàng).
- **Đăng nhập một lần với `storage_state`**:
  - Fixture `test_user` đăng ký tài khoản mới ngẫu nhiên (UUID email + mật khẩu mạnh) cho mỗi phiên/worker `pytest-xdist`.
  - Fixture `auth_state` đăng nhập một lần qua giao diện `/auth/login`, lưu trạng thái vào `tmp_path_factory.mktemp("auth") / "state.json"` (thư mục tạm của pytest, tách biệt theo từng worker khi chạy `-n 2` và không đưa lên Git).
  - Fixture `logged_in_page` tạo browser context mới với `storage_state=auth_state` để các test cần đăng nhập tái sử dụng mà không phải đăng nhập lặp lại.
- **Ba marker chính** khai báo trong `pytest.ini` (cùng `--strict-markers`):
  - `smoke`: các kiểm thử nhanh, ưu tiên kiểm tra luồng chính (5 case: 4 UI + 1 API `/status`).
  - `api`: các kiểm thử tầng API bằng `APIRequestContext` (11 case).
  - `ui`: các kiểm thử giao diện và network route bằng Playwright (15 case).

### 5. Bộ 12 test giao diện theo 6 nhóm chức năng

Bộ UI chức năng gồm **12 hàm test (13 test case)** phủ đủ 6 nhóm theo hướng dẫn (tận dụng 4 smoke test từ Sprint 1 và bổ sung 8 hàm test mới), chưa tính 2 test `page.route()` trong `tests/ui/test_network.py`. Tất cả 12/12 hàm (13/13 case) đều chạy xanh.

| # | Nhóm chức năng | Hàm test | File | Page Object / Fixture | Assertion chính |
| --- | --- | --- | --- | --- | --- |
| 1 | Danh sách và tìm kiếm | `test_search_pliers_shows_only_matching_products` | `tests/ui/test_smoke.py` | `HomePage`, `page` | Caption chứa `pliers`; danh sách không rỗng; mọi tên đều chứa `pliers` |
| 2 | Danh sách và tìm kiếm | `test_search_unknown_keyword_shows_no_results_message` | `tests/ui/test_catalog.py` | `HomePage`, `page` | Hiện `"There are no products found."` và 0 thẻ sản phẩm |
| 3 | Danh sách và tìm kiếm | `test_sort_by_price_orders_products` (`price,asc`, `price,desc`) | `tests/ui/test_catalog.py` | `HomePage`, `page` | Giá các sản phẩm hiển thị được sắp xếp đúng chiều tăng/giảm |
| 4 | Bộ lọc | `test_filter_category_hammer_shows_matching_products` | `tests/ui/test_catalog.py` | `HomePage`, `page` | Sau khi chọn danh mục `Hammer`, danh sách không rỗng và mọi tên sản phẩm chứa `hammer` |
| 5 | Chi tiết sản phẩm | `test_add_three_claw_hammers_updates_cart_badge` | `tests/ui/test_smoke.py` | `HomePage`, `ProductPage`, `page` | Tên là `Claw Hammer`, hiện toast thêm giỏ thành công, badge giỏ bằng `3` |
| 6 | Chi tiết sản phẩm | `test_product_detail_displays_matching_name_and_price` | `tests/ui/test_catalog.py` | `HomePage`, `ProductPage`, `page` | Trang chi tiết hiển thị đúng tên và đơn giá của sản phẩm đã bấm ở trang chủ |
| 7 | Giỏ hàng | `test_cart_line_price_equals_unit_price_times_quantity` | `tests/ui/test_cart_ui.py` | `HomePage`, `ProductPage`, `CartPage`, `page` | Thành tiền dòng bằng `unit_price * 2`; tổng giỏ bằng tổng các dòng |
| 8 | Giỏ hàng | `test_cart_continue_shopping_returns_to_home` | `tests/ui/test_cart_ui.py` | `HomePage`, `ProductPage`, `CartPage`, `page` | Bấm `Continue Shopping` quay lại hiển thị lưới sản phẩm trang chủ |
| 9 | Xác thực | `test_login_nonexistent_email_shows_error` | `tests/ui/test_smoke.py` | `LoginPage`, `page` | Hiện `"Invalid email or password"` và URL vẫn ở `/auth/login` |
| 10 | Xác thực | `test_login_empty_form_shows_required_errors` | `tests/ui/test_account_contact.py` | `LoginPage`, `page` | Hiện cả `"Email is required"` và `"Password is required"` |
| 11 | Liên hệ, tài khoản | `test_empty_contact_form_shows_required_errors` | `tests/ui/test_smoke.py` | `ContactPage`, `page` | Hiện cả `"Subject is required"` và `"Message is required"` |
| 12 | Liên hệ, tài khoản | `test_logged_in_account_page_shows_user_menu` *(dùng `logged_in_page`)* | `tests/ui/test_account_contact.py` | `AccountPage`, **`logged_in_page`** | Mở `/account` không cần đăng nhập lại; tiêu đề là `"My account"` và menu người dùng chứa `"QA Bot"` |

### 6. Cách chạy và kết quả đã xác minh

Chạy tại thư mục gốc repo (Windows PowerShell, môi trường ảo `.venv`):

```powershell
pytest --collect-only -q
pytest -m api -v
pytest tests/ui/test_network.py -v
pytest -m smoke -v
pytest -n 2 -v
```

Kết quả chạy thực tế ngày 11/12/2026 trên Windows 11, Python 3.12.10, pytest 9.2.0, Playwright 1.64.1, Chromium:

```text
pytest --collect-only -q          -> 26 tests collected (11 API, 2 route, 13 UI chức năng)
pytest -m api -v                  -> 11 passed, 15 deselected in 40.57s
pytest tests/ui/test_network.py -v -> 2 passed in 14.73s
pytest -m smoke -v                -> 5 passed, 21 deselected in 13.74s
pytest -n 2 -v                    -> 26 passed in 35.48s
```

### 7. Pull Request và GitHub Actions CI

- Pull Request nửa đầu Sprint 2: [PR #3](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/3) (nhánh `sprint-2/api-route-data`, base tạm `sprint-1/smoke-tests` trong lúc chờ [PR #1](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/1) được merge vào `main`; [PR #2](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/2) hiện thuộc Sprint 2B).
- Workflow CI (`.github/workflows/ci.yml`) khởi chạy Toolshop Docker nội bộ và chạy toàn bộ suite trên 3 trình duyệt với `-n 2 --reruns 1`, tải lên artifact `report-chromium`, `report-firefox`, `report-webkit`.
- Lượt Actions đã xác minh xanh cả 3 trình duyệt (`test (chromium)`, `test (firefox)`, `test (webkit)`): [Actions run #4](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/runs/48725349759).

---

### 8. Bổ sung tương tác trước khi kết thúc Sprint 2

`tests/ui/test_interactions.py` bổ sung hai tình huống:

| Test | Các bước | Kết quả mong đợi |
| --- | --- | --- |
| `test_price_slider_max_20_shows_only_products_up_to_20` | Mở trang chủ; focus thanh trượt tối đa; bấm PageDown bốn lần, chờ từng phản hồi danh sách | Giá trị tối đa bằng 20; tên sản phẩm khớp phản hồi cuối; danh sách giá không rỗng và mọi giá trong khoảng (0, 20] |
| `test_footer_github_link_opens_in_new_tab` | Mở trang chủ; bắt sự kiện trang mới khi bấm link GitHub ở footer | Tab mới mở đúng repo Toolshop; tab gốc giữ URL và danh sách sản phẩm |

Locator và thao tác nằm trong `HomePage`; test giữ assertion. Không dùng chờ cố định.

```powershell
pytest tests/ui/test_interactions.py -v
```

Kết quả kiểm tra ngày 11/12/2026 trên Toolshop Docker PROD cục bộ, Chromium:

```text
pytest tests/ui/test_interactions.py -v --tracing retain-on-failure
2 passed in 27.81s
pytest -n 2 -q
28 passed in 9.91s
```

Tổng hiện tại của nhánh nửa đầu Sprint 2 là 28 case (11 API, 2 route, 15 UI chức năng).


---

## Báo cáo Sprint 2B: BDD và CI

### Mục tiêu và kịch bản

Luồng nghiệp vụ: tìm sản phẩm → chọn số lượng → thêm vào giỏ → kiểm tra sản phẩm,
số lượng, tiền dòng và tổng giỏ. Feature nằm tại `tests/bdd/features/cart.feature`;
step definition tại `tests/bdd/test_cart.py`, dùng lại `HomePage`, `ProductPage`,
`CartPage`. Locator vẫn chỉ nằm trong `pages/`.

`Scenario Outline` chạy một lần cho mỗi dòng `Examples`; `<keyword>`, `<product>`,
`<quantity>` được thay bằng dữ liệu dưới đây. `target_fixture` truyền trang sản
phẩm, đơn giá và trang giỏ hàng giữa các bước.

| keyword | product | quantity | Kiểm tra chính |
| --- | --- | --- | --- |
| pliers | Combination Pliers | 1 | Đúng sản phẩm, số lượng 1; tiền dòng = đơn giá × 1; tổng = tổng tiền dòng |
| hammer | Claw Hammer | 3 | Đúng sản phẩm, số lượng 3; tiền dòng = đơn giá × 3; tổng = tổng tiền dòng |

Ngoài ra kiểm tra caption tìm kiếm, tên sản phẩm trước khi thêm và badge đúng số
lượng trước khi mở giỏ. Tiền được so bằng `pytest.approx` để xử lý sai số số thực.
`pytest.ini` dùng `bdd_features_base_dir = tests/bdd/features`.

### Toolshop cục bộ và lệnh chạy

Cần Docker Desktop chạy Linux containers. Thư mục `toolshop/` gồm
`docker-compose.yml`, `nginx.conf`, `start.sh`, dùng image Testsmith `sprint5:2.5`.
Chạy bằng Git Bash trên Windows hoặc Bash trên Linux/macOS:

```bash
bash toolshop/start.sh
```

Script dựng các container, chờ MariaDB, nạp lại dữ liệu seed và chờ UI/API sẵn
sàng. Chỉ dùng môi trường này cho kiểm thử nội bộ. Nạp seed sẽ đặt lại dữ liệu
trong các container Toolshop của dự án.

Trong PowerShell, sau khi bật `.venv`, đặt URL cục bộ rồi chạy:

```powershell
$env:BASE_URL = 'http://localhost:4200'
$env:API_URL = 'http://localhost:8091'
$env:ROUTE_PREFIX = ''
pytest tests/bdd --collect-only -q
pytest tests/bdd -v
pytest
```

Kết quả thực tế ngày 11/12/2026, Windows, Python 3.12.10, Chromium, Toolshop Docker
cục bộ; lượt BDD bật thêm `--tracing on --html=report-bdd.html --self-contained-html`:

```text
pytest tests/bdd --collect-only -q
2 tests collected in 0.07s

pytest tests/bdd -v --tracing on --html=report-bdd.html --self-contained-html
2 passed in 11.51s

pytest
collected 6 items
6 passed in 8.85s
```

Kết quả lịch sử trước tích hợp (commit 7aa110e) gồm 4 smoke test Sprint 1 và 2 trường hợp BDD. Trên Toolshop PROD,
BDD đạt `2 passed in 59.74s`, toàn bộ đạt `6 passed in 22.91s` cùng ngày.

### GitHub Actions và bằng chứng

[![CI](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/workflows/ci.yml)

[![CI nhánh Sprint 2B](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/workflows/ci.yml/badge.svg?branch=sprint-2%2Fbdd-ci)](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions?query=branch%3Asprint-2%2Fbdd-ci)

Badge theo dõi `main`; khi PR còn chờ merge, xem lượt chạy trên PR để biết kết quả
của mã nguồn mới. Không dùng badge `main` để kết luận CI trên PR.
Badge đầu hiện `no status` vì workflow chưa vào `main`; badge thứ hai theo dõi
nhánh Sprint 2B. Sau khi merge, đối chiếu lượt chạy mới trên `main`.

Workflow `.github/workflows/ci.yml` có 3 trigger: push vào `main`, `pull_request`,
`workflow_dispatch`. Ma trận chạy trên `ubuntu-latest` với Chromium, Firefox,
WebKit; `fail-fast: false`, giới hạn 25 phút mỗi job. CI dựng Toolshop riêng, nạp
seed, chờ dịch vụ và dùng `BASE_URL=http://localhost:4200`,
`API_URL=http://localhost:8091`. Nhánh Sprint 2B chạy toàn bộ `pytest`, không lọc
`-m smoke`; dùng 2 worker và tối đa 1 lần chạy lại theo mẫu lớp.

Mỗi job luôn upload artifact riêng `report-chromium`, `report-firefox`,
`report-webkit`, giữ 7 ngày. Artifact chứa `report.html` tự chứa và
`test-results/` (trace, screenshot khi lỗi). Tải tại Actions → lượt chạy →
Artifacts, giải nén ngoài repo, mở `report.html`; mở trace bằng:

```powershell
playwright show-trace <thu-muc-da-giai-nen>/test-results/<ten-test>/trace.zip
```

Có thể tạo trace minh họa cục bộ bằng `pytest tests/bdd -v --tracing on`.
Không commit `.env`, `.venv/`, `test-results/` hay `report*.html`.

Lượt [CI của PR Sprint 2B #2](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/runs/48720905078)
đã xanh cả ba job; đã tải và đọc từng artifact, mỗi báo cáo HTML có 6 test pass.
Do tất cả test đều pass, các artifact của lượt này chỉ có `report.html`;
`retain-on-failure` không giữ trace của test xanh.

![CI xanh trên PR Sprint 2B, đủ Chromium Firefox WebKit](docs/images/ci-pr-green.png)

Ảnh trên chụp lượt `48720905078`, commit `ee60e18`, nhánh `sprint-2/bdd-ci`, sự kiện
`pull_request`; đây là CI trên PR, chưa phải CI trên `main`.

![Trace Viewer mở trace BDD giỏ hàng cục bộ](docs/images/trace-viewer.png)

Ảnh Trace Viewer lấy từ lượt cục bộ `pytest tests/bdd -v --tracing on` đã đạt
`2 passed in 11.51s`, Toolshop Docker. Kịch bản `hammer / Claw Hammer / 3` hiển
thị các thao tác và giỏ hàng: đơn giá `$11.48`, tiền dòng và tổng `$34.44`.
Đây là trace test pass được bật để minh họa, không phải trace lỗi CI.

Bài cá nhân buổi 3 đã có [PR #1](https://github.com/letrungviet2005/toolshop-practice/pull/1)
và [lượt CI ba trình duyệt xanh](https://github.com/letrungviet2005/toolshop-practice/actions/runs/48720425115).
Lệnh cục bộ `pytest tests/buoi3 -v` đạt `6 passed in 40.76s` trên PROD; workflow
cá nhân chạy các bài đã hoàn thành `tests/buoi1 tests/buoi3`.

### Tích hợp và thứ tự Pull Request

Nhánh BDD đã tích hợp nhánh `sprint-2/api-route-data`: giữ smoke, API, route, data-driven và UI, thêm 2 case BDD. `pytest.ini` trỏ `tests/bdd/features`.

Thứ tự nghiệm thu: [#1](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/1) → [#3](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/3) → [#2](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/2) → [#4](https://github.com/letrungviet2005/Lab01_AutomationTesting/pull/4).
Các base trung gian chỉ để tách diff; không merge PR vào nhánh trung gian. Sau khi PR trước merge vào main, đổi base PR kế tiếp về main, kiểm tra lại diff, CI và approval.

`main` giữ yêu cầu một approval và ba check `test (chromium)`, `test (firefox)`, `test (webkit)`; approval cũ bị hủy khi push mới. CI và ảnh trên main còn chờ merge thực tế.


Kết quả sau tích hợp ngày 11/12/2026, Toolshop Docker PROD cục bộ, Chromium:

```text
pytest tests/bdd -v
2 passed in 2.56s
pytest -n 2 -q
30 passed in 11.54s
```

Suite gồm 11 API, 2 route, 15 UI chức năng và 2 case BDD; pytest thu thập mỗi dòng Examples thành một case.


---

## Sprint 3 – Kiểm thử BUGGY, Báo cáo lỗi và Quy trình AI có kiểm chứng

### 1. Chạy kiểm thử trên PROD và BUGGY

**Chạy trên PROD** (dùng cấu hình mặc định trong `.env`):

```powershell
pytest -n 2 -v
```

**Chạy trên BUGGY** (Windows PowerShell — không sửa code test, chỉ đặt biến môi trường):

```powershell
$env:BASE_URL="https://with-bugs.practicesoftwaretesting.com"
$env:API_URL="https://api-with-bugs.practicesoftwaretesting.com"
$env:ROUTE_PREFIX="/#"
pytest -n 2 -v --screenshot only-on-failure --tracing retain-on-failure
```

**Chạy trên BUGGY** (macOS / Linux):

```bash
BASE_URL=https://with-bugs.practicesoftwaretesting.com \
API_URL=https://api-with-bugs.practicesoftwaretesting.com \
ROUTE_PREFIX=/# \
pytest -n 2 -v --screenshot only-on-failure --tracing retain-on-failure
```

### 2. Job BUGGY trong GitHub Actions CI

Workflow [.github/workflows/ci.yml](.github/workflows/ci.yml) chạy song song:
- **Job `test` (bắt buộc cho `main`)**: chạy toàn bộ bộ test (33 test case sau tích hợp) trên Toolshop Docker PROD với 3 trình duyệt `chromium`, `firefox`, `webkit`, xuất artifact `report-chromium`, `report-firefox`, `report-webkit`.
- **Job `buggy` (`continue-on-error: true`, không đưa vào check bắt buộc của `main`)**: dựng Toolshop Docker bản `SPRINT=sprint5-with-bugs` với `ROUTE_PREFIX=/#`, chạy nguyên vẹn bộ test trên `chromium` không dùng `--reruns` và xuất artifact `report-buggy` (`report-buggy.html` + `test-results/`).

### 3. Bằng chứng CI và Trace Viewer

![Lượt CI xanh trên Pull Request](docs/images/ci-pr-green.png)

![Trace Viewer kiểm tra chi tiết từng bước và snapshot](docs/images/trace-viewer.png)

### 4. Tổng hợp kiểm thử và Báo cáo lỗi BUGGY

- **Kết quả lịch sử trước tích hợp tại commit `85e3904` (29 case, ngày 11/12/2026)**:
  - Trên PROD: **`29 passed`** (xanh 100%, gồm 11 API + 2 network route + 16 UI).
  - Trên BUGGY: **`10 failed, 18 passed, 1 error`**, trong đó đã phân loại và xác minh **5 lỗi có cơ sở** (`BUG-001`, `BUG-002`, `BUG-004`, `BUG-005`, `BUG-006`); `BUG-003` không tính vì snapshot có thông báo 0 sản phẩm, loại hai ca kiểm thông báo rỗng (`BUG-003`) khỏi tổng lỗi và phân loại bốn ca khác môi trường.
- Xem chi tiết từng lỗi, bước tái hiện thủ công, đối chiếu PROD/BUGGY và ảnh bằng chứng tại: **[docs/BUG_REPORT.md](docs/BUG_REPORT.md)**.

### 5. Bảng Test Case tổng hợp

| ID | Nhóm / Chức năng | Mô tả & Node ID | Các bước | Dữ liệu | Kết quả mong đợi |
| --- | --- | --- | --- | --- | --- |
| TC-01 | API / Health | `tests/api/test_products_api.py::test_status_returns_toolshop` | Gọi GET /status; đọc JSON | — | HTTP 200, `app_name == "Toolshop"` |
| TC-02 | API / Sản phẩm | `tests/api/test_products_api.py::test_products_first_page_has_pagination_and_product_shape` | Gọi GET /products?page=1; kiểm khóa và từng item | `page=1` | Đủ khóa phân trang, `id`/`name`/`price > 0` hợp lệ |
| TC-03 | API / Tìm kiếm | `tests/api/test_products_api.py::test_search_api_returns_only_matching_names` (4 case) | Đọc từng keyword JSON; gọi search; kiểm từng tên | [data/search_keywords.json](data/search_keywords.json) | Danh sách không rỗng, mọi tên chứa từ khóa |
| TC-04 | API / Lỗi 4xx | `tests/api/test_products_api.py::test_protected_or_missing_resource_returns_4xx` (2 case) | Gọi từng path không có Authorization; kiểm status | `/users/me`, `/products/does-not-exist` | Trả về `401` và `404` |
| TC-05 | API / Đăng ký | `tests/api/test_users_api.py::test_register_empty_body_returns_422_with_field_errors` | POST đăng ký với payload rỗng; đọc lỗi | `{}` | HTTP 422, có lỗi `email` và `password` |
| TC-06 | API / Hồ sơ có token | `tests/api/test_users_api.py::test_users_me_with_token_returns_own_profile` | Tạo user/token bằng fixture; GET /users/me | `auth_headers`, `test_user` | HTTP 200, `email` khớp `test_user` |
| TC-07 | API / Giỏ hàng | `tests/api/test_carts_api.py::test_cart_add_product_quantity_two_is_stored` | Tạo giỏ; thêm sản phẩm số lượng 2; GET giỏ | `new_cart`, `quantity=2` | `GET /carts/{id}` có 1 mục, `quantity == 2` |
| TC-08 | Route / Chặn ảnh | `tests/ui/test_network.py::test_home_without_images_still_lists_products` | Đăng ký route.abort ảnh; mở trang chủ | `route.abort()` ảnh | Danh sách sản phẩm vẫn hiển thị, có URL ảnh bị chặn |
| TC-09 | Route / Lưới rỗng | `tests/ui/test_network.py::test_home_with_empty_product_list_shows_no_results` | Mock JSON danh sách rỗng; mở trang chủ | `EMPTY_PAGE` | Hiện `"There are no products found."`, 0 thẻ |
| TC-10 | UI / Tìm kiếm | `tests/ui/test_smoke.py::test_search_pliers_shows_only_matching_products` | Mở trang chủ; tìm pliers; đọc tên kết quả | `pliers` | Mọi sản phẩm trả về chứa `pliers` |
| TC-11 | UI / Tìm không thấy | `tests/ui/test_catalog.py::test_search_unknown_keyword_shows_no_results_message` | Tìm zzz-no-such-tool; kiểm trạng thái rỗng | `zzz-no-such-tool` | Hiện `"There are no products found."`, 0 thẻ |
| TC-12 | UI / Sắp xếp giá | `tests/ui/test_catalog.py::test_sort_by_price_orders_products` (2 case) | Chọn từng chiều sort; đọc dãy giá | `price,asc`, `price,desc` | Danh sách giá đúng thứ tự tăng/giảm |
| TC-13 | UI / Bộ lọc | `tests/ui/test_catalog.py::test_filter_category_hammer_shows_matching_products` | Chọn danh mục Hammer; đọc tên sản phẩm | Danh mục `Hammer` | Mọi sản phẩm hiển thị chứa `hammer` |
| TC-14 | UI / Chi tiết | `tests/ui/test_smoke.py::test_add_three_claw_hammers_updates_cart_badge` | Mở Claw Hammer; nhập 3; thêm giỏ | `Claw Hammer`, SL `3` | Toast thành công, badge giỏ hàng bằng `3` |
| TC-15 | UI / Chi tiết | `tests/ui/test_catalog.py::test_product_detail_displays_matching_name_and_price` | Đọc tên/giá ở catalog; mở chi tiết; đối chiếu | Sản phẩm đầu trang | Tên và đơn giá chi tiết khớp trang chủ |
| TC-16 | UI / Nhãn header | `tests/ui/test_catalog.py::test_header_displays_contact_and_search_labels` | Mở trang chủ; đọc nhãn Contact và Search | — | Menu ghi `Contact`, nút tìm ghi `Search` |
| TC-17 | UI / Giỏ hàng | `tests/ui/test_cart_ui.py::test_cart_line_price_equals_unit_price_times_quantity` | Thêm Combination Pliers số lượng 2; mở giỏ; tính tiền | `Combination Pliers`, SL `2` | Thành tiền dòng = `unit_price * 2`, tổng khớp |
| TC-18 | UI / Giỏ hàng | `tests/ui/test_cart_ui.py::test_cart_continue_shopping_returns_to_home` | Thêm Hammer; đợi giỏ có hàng; bấm Continue Shopping | `Hammer` | Bấm `Continue Shopping` về lại lưới trang chủ |
| TC-19 | UI / Xác thực | `tests/ui/test_smoke.py::test_login_nonexistent_email_shows_error` | Điền email không tồn tại và mật khẩu thử nghiệm; Login | Email không tồn tại | Hiện `"Invalid email or password"`, giữ URL `/auth/login` |
| TC-20 | UI / Xác thực | `tests/ui/test_account_contact.py::test_login_empty_form_shows_required_errors` | Mở Login; gửi form trống | Form trống | Hiện `"Email is required"` và `"Password is required"` |
| TC-21 | UI / Liên hệ | `tests/ui/test_smoke.py::test_empty_contact_form_shows_required_errors` | Mở Contact; gửi form trống | Form trống | Hiện `"Subject is required"` và `"Message is required"` |
| TC-22 | UI / Tài khoản | `tests/ui/test_account_contact.py::test_logged_in_account_page_shows_user_menu` | Tái sử dụng storage_state; mở Account | `logged_in_page` | Mở `/account`, tiêu đề `"My account"`, menu có `"QA Bot"` |
| TC-23 | UI / Liên hệ (AI) | `tests/ui/test_contact_ai.py::test_contact_without_subject_shows_error` | Điền các trường khác hợp lệ; bỏ subject; gửi | Bỏ trống `subject` | Hiện `"Subject is required"` |
| TC-24 | UI / Đính kèm tệp | `tests/ui/test_contact_ai.py::test_contact_non_empty_attachment_shows_error` | Tạo tệp không rỗng; điền form; attach; gửi | `tmp_path/note.txt` (không rỗng) | Hiện `"File should be empty."` |
| TC-25 | UI / Thanh trượt | `tests/ui/test_interactions.py::test_price_slider_max_20_shows_only_products_up_to_20` | Mở catalog; PageDown bốn lần trên thanh trượt; chờ phản hồi | Max 100 → 20 | Max 20, danh sách khớp phản hồi, mọi giá <= 20 |
| TC-26 | UI / Tab mới | `tests/ui/test_interactions.py::test_footer_github_link_opens_in_new_tab` | Bắt page mới; bấm link GitHub footer; kiểm hai tab | Link repo Toolshop | Tab mới đúng repo, tab gốc giữ catalog |
| TC-27 | BDD / Mua hàng | `tests/bdd/test_cart.py` (2 Examples) | Tìm → mở sản phẩm → thêm số lượng → mở giỏ → đối chiếu | pliers / Combination Pliers / 1; hammer / Claw Hammer / 3 | Đúng sản phẩm, số lượng, tiền dòng và tổng |

### 6. Sử dụng AI

Quy trình minh họa trên [tests/ui/test_contact_ai.py](tests/ui/test_contact_ai.py) giữ nguyên cả hai commit để đối chiếu (commit 1: bản AI sinh ra nguyên vẹn; commit 2: bản đã soát và sửa theo quy ước của repo):

| Test | Công cụ | AI viết gì | Sai hoặc thiếu ở đâu | Đã sửa thành | Commit |
| --- | --- | --- | --- | --- | --- |
| `test_contact_without_subject_shows_error` | AI Agent (bản nháp đầu) | Dùng `page.goto("/contact")`, gọi trực tiếp `page.get_by_test_id(...)` cho 5 phần tử và chỉ kiểm `expect(page.get_by_test_id("subject-error")).to_be_visible()` | (1) Gọi `page.goto("/contact")` trực tiếp không qua `BasePage.route_prefix` nên lỗi đường dẫn trên BUGGY (`/#`); (2) Vi phạm POM vì để locator trong `tests/`; (3) Assertion lỏng, chỉ kiểm hiển thị mà không kiểm đúng nội dung chữ `"Subject is required"`; (4) Thiếu docstring 3 dòng | Chuyển sang dùng `ContactPage(page).open()`, dùng thuộc tính Page Object (`first_name`, `last_name`, `email`, `message`, `submit()`), siết assertion thành `expect(contact.errors).to_contain_text(["Subject is required"])`, bổ sung docstring 3 dòng và thêm test đính kèm tệp không rỗng `test_contact_non_empty_attachment_shows_error` kiểm `"File should be empty."` | Draft: [`2d57408`](https://github.com/letrungviet2005/Lab01_AutomationTesting/commit/2d57408) → Sửa: [`f52c86d`](https://github.com/letrungviet2005/Lab01_AutomationTesting/commit/f52c86d) |


### Trạng thái chuẩn bị nghiệm thu sau audit

Bản tích hợp giữ đủ smoke, API, route, UI, BDD và job BUGGY. Thu thập thực tế đủ 33 case: 11 API, 2 BDD, 2 route và 18 UI chức năng (gồm upload, thanh trượt, tab mới).

Kết quả ngày 11/12/2026 trên Toolshop Docker PROD cục bộ, Chromium:

```text
pytest --collect-only -q
33 tests collected in 0.10s
pytest tests/bdd -v
2 passed in 3.05s
pytest -m smoke -q
5 passed, 28 deselected in 4.58s
pytest -n 2 -q --tracing retain-on-failure --screenshot only-on-failure --html=report.html --self-contained-html
33 passed in 47.97s
```

Bốn smoke UI gốc giữ nguyên; case smoke thứ năm là API /status. HTML và trace không đưa vào commit; CI lưu trong artifact.

- `letrungviet2005`: chủ repo, Admin; `DinhDuong1610`: collaborator Write; `meomeohuhu`: collaborator Write (kiểm tra lại 11/12/2026); không còn lời mời Pending.
- PR #1 → #3 → #2 → #4; tất cả chưa merge và chưa có approval tại thời điểm cập nhật. Yêu cầu review PR #1 đã gửi tới `DinhDuong1610`.
- `main` bắt buộc PR, một approval và ba check `test (chromium)`, `test (firefox)`, `test (webkit)`; job BUGGY không bắt buộc.
- Chưa có Actions trên main. Hai ảnh hiện tại là minh chứng PR BDD và trace cục bộ; chỉ bổ sung ảnh main sau lượt chạy thật, qua PR tiếp theo.


### CI của bản tích hợp đã xác minh

Lượt [48802339933](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions/runs/48802339933), commit `6bc5deb`, nhánh `sprint-3/buggy-ci`, sự kiện pull_request ngày 11/12/2026:

- Ba job `test (chromium)`, `test (firefox)`, `test (webkit)` xanh; từng HTML artifact có **33 Passed**.
- Job BUGGY đỏ theo cấu hình dự kiến: **13 Failed, 19 Passed, 1 Error**; artifact có 14 trace và 12 screenshot. Hai case BDD đỏ trùng BUG-002; lỗi slider mới để chờ tái hiện, không cộng vào năm lỗi trong báo cáo.
- Workflow tổng thể thành công do BUGGY có `continue-on-error: true`; đây là CI trên PR, chưa phải trên main.
- Bản ghi này trỏ tới đúng commit đã chạy. Kết quả commit tài liệu tiếp theo xem tại [Actions của nhánh Sprint 3](https://github.com/letrungviet2005/Lab01_AutomationTesting/actions?query=branch%3Asprint-3%2Fbuggy-ci).
