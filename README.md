# Lab 6: Kiểm thử & Phân tích Mã nguồn Tĩnh trong DevOps

[![Lab 6 Testing & Static Analysis CI](https://github.com/tudavid9a-stack/lab6-devops-testing/actions/workflows/lab6-ci.yml/badge.svg)](https://github.com/tudavid9a-stack/lab6-devops-testing/actions/workflows/lab6-ci.yml)

## Thông tin Sinh viên
- **Họ và tên:** Lê Anh Tú
- **Lớp:** KTPM K22B
- **MSSV:** DTC235180185
- **GitHub:** https://github.com/tudavid9a-stack

## Kiến trúc 3 Loại Kiểm thử trong Lab 6

| Tiêu chí | Postman / Newman | OWASP ZAP | SonarQube |
|----------|:----------------:|:---------:|:---------:|
| **Loại kiểm thử** | Functional Test | DAST (Dynamic Security) | SAST (Static Analysis) |
| **Chạy ứng dụng?** | Có | Có | Không |
| **Phát hiện gì?** | API sai logic, status code, schema, response time | Reflected XSS (`/api/search`), lộ thông tin (`/api/debug`), thiếu security headers | Bugs, Code Smells, Security Hotspots, Duplications |
| **Cần source code?** | Không (chỉ cần URL API) | Không (chỉ cần URL ứng dụng) | Có |
| **Giai đoạn CI** | Sau khi app chạy / deploy | Sau khi app chạy / deploy | Trước khi build / merge |
| **Tự động hóa** | `newman run` | ZAP API / Docker daemon | `sonar-scanner` |

## Cấu trúc thư mục

```text
lab6-devops-testing/
├── .github/workflows/lab6-ci.yml   # GitHub Actions chạy Newman + OWASP ZAP + SonarQube
├── package.json                    # Express + CORS dependencies
├── server.js                       # Student API (có chủ đích chứa lỗi XSS/debug để ZAP/Sonar phát hiện)
├── Student-API-Tests.json          # Postman Collection (5 requests)
├── sonar-project.properties        # Cấu hình SonarQube
├── ci-test.sh                      # Script CI tổng hợp (SAST + API Test + DAST)
├── ho_ten_mssv.txt                 # Thông tin sinh viên
└── README.md
```

## Hướng dẫn chạy local

1. **Cài dependencies & khởi động Sample API:**
   ```bash
   npm install
   node server.js
   ```
2. **Chạy Functional API Tests với Newman:**
   ```bash
   npx newman run Student-API-Tests.json --reporters cli,json --reporter-json-export newman-report.json
   ```
3. **Chạy SAST với SonarQube & DAST với OWASP ZAP:**
   - Khởi động SonarQube: `docker run -d --name lab6-sonarqube -p 9000:9000 -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true sonarqube:lts-community`
   - Khởi động OWASP ZAP (port 8080, bật API, tắt API Key) và chạy `bash ci-test.sh`.
