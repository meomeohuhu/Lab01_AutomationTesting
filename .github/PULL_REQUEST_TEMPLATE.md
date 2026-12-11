## Mô tả thay đổi
- 

## Liên kết kiểm thử / CI
- Lượt GitHub Actions CI: 
- Môi trường đã chạy: `[ ] PROD` / `[ ] BUGGY`

## Checklist trước khi merge
- [ ] Toàn bộ test chạy xanh trên PROD (`pytest -n 2 -v`)
- [ ] Locator chỉ nằm trong `pages/`, không dùng `expect()`/`assert` trong `pages/`
- [ ] Không có `time.sleep()` hay `wait_for_timeout()` trong `tests/` và `pages/`
- [ ] Không commit `.env`, `.venv/`, `__pycache__/`, `test-results/`, `report*.html`
