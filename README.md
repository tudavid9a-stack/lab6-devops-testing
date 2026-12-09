# Lab 6: Kiểm thử & Phân tích Mã nguồn Tĩnh trong DevOps

[![Lab 6 Testing & Static Analysis CI](https://github.com/tudavid9a-stack/lab6-devops-testing/actions/workflows/lab6-ci.yml/badge.svg)](https://github.com/tudavid9a-stack/lab6-devops-testing/actions/workflows/lab6-ci.yml)

## Thông tin Sinh viên
- **Họ và tên:** Lê Anh Tú
- **Lớp:** KTPM K22B
- **MSSV:** DTC235180185
- **GitHub:** https://github.com/tudavid9a-stack

## Kết quả Kiểm thử Thực tế (GitHub Actions Run #48224034668)

| Tiêu chí | Postman / Newman | OWASP ZAP | SonarQube 9.9.8 |
|----------|:----------------:|:---------:|:---------------:|
| **Loại kiểm thử** | Functional Test | DAST (Dynamic Security) | SAST (Static Analysis) |
| **Chạy ứng dụng?** | Có | Có | Không |
| **Phát hiện gì?** | API sai logic, status code, schema, response time | Reflected XSS (`/api/search`), thiếu security headers, lộ thông tin | Bugs, Code Smells, Security Hotspots, Duplications |
| **Cần source code?** | Không (chỉ cần URL API) | Không (chỉ cần URL ứng dụng) | Có |
| **Giai đoạn CI** | Sau khi app chạy / deploy | Sau khi app chạy / deploy | Trước khi build / merge |
| **Tự động hóa** | `newman run` | ZAP API / Docker daemon | `sonar-scanner` |
| **Kết quả thực tế** | **5/5 requests, 12/12 assertions PASS** | **41 alerts (2 High, 14 Medium, 13 Low, 12 Info)** | **2 Security Hotspots (`S5122`, `S5689`), 0 Bugs, 0 Code Smells** |

## Cấu trúc thư mục

```text
lab6-devops-testing/
├── .github/workflows/lab6-ci.yml   # GitHub Actions chạy Newman + OWASP ZAP + SonarQube
├── package.json                    # Express + CORS dependencies
├── server.js                       # Student API (chứa chủ đích lỗi XSS/debug để ZAP/Sonar quét)
├── Student-API-Tests.json          # Postman Collection (5 requests, 12 assertions)
├── sonar-project.properties        # Cấu hình SonarQube
├── ci-test.sh                      # Script CI tổng hợp (SAST + API Test + DAST)
├── ho_ten_mssv.txt                 # Thông tin sinh viên
└── README.md
```
