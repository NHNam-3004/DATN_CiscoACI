[![Terraform Version](https://img.shields.io/badge/terraform-%5E1.3-blue)](https://www.terraform.io)

# DATN_CiscoACI - Tự động hóa hạ tầng Cisco ACI với Network-as-Code (NaC)

## Tổng quan (Overview)
Repository này lưu trữ mã nguồn triển khai và cấu hình tự động hóa hạ tầng mạng trung tâm dữ liệu **Cisco ACI** phục vụ cho Đồ án tốt nghiệp ngành Viễn thông – Học viện Công nghệ Bưu chính Viễn thông (PTIT).

Dự án áp dụng phương pháp **Network-as-Code (NaC)** kết hợp **Terraform** và mô hình dữ liệu **YAML** để tự động hóa toàn bộ quy trình cấu hình ban đầu (Day-0 / Day-1) trên môi trường **Cisco ACI 6.2**. Mã nguồn được xây dựng, tùy chỉnh và thử nghiệm trên môi trường lab *Getting Started with Cisco ACI 6.2* (Cisco dCloud), dựa trên nền tảng [Cisco Network-as-Code (NaC)](https://netascode.cisco.com/).

* **Tác giả:** Nguyễn Hoài Nam/Đỗ Tiến Mạnh/Nguyễn Quang Tuyền
* **Đề tài:** Kiến trúc trung tâm dữ liệu Cisco ACI và tự động hóa hạ tầng mạng

## Yêu cầu chuẩn bị (Getting Started)
* Đã cài đặt **Terraform** (phiên bản `>= 1.3`).
* Có sẵn môi trường lab **Cisco ACI 6.2** (đặt lịch lab *Getting Started with Cisco ACI 6.2* trên Cisco dCloud hoặc sử dụng APIC thực tế/giả lập).
* Cập nhật thông tin kết nối APIC (địa chỉ IP, tài khoản, mật khẩu) trong các file `terraform.tfvars` của từng thư mục trước khi chạy.

## Cấu trúc thư mục (File Structure)
```text
├── 1 - Node Policies
│   ├── data
│   │   └── static-node-mgmt-addresses.nac.yaml
│   ├── main.tf
│   ├── terraform.tfvars
│   └── variables.tf
├── 2 - Fabric Policies
│   ├── data
│   │   └── configuration.nac.yaml
│   ├── main.tf
│   ├── terraform.tfvars
│   └── variables.tf
├── 3 - Access Policies
│   ├── data
│   │   ├── 1_pools.nac.yaml
│   │   ├── 2_domains.nac.yaml
│   │   ├── 3_policies.nac.yaml
│   │   ├── 4_policy-groups.nac.yaml
│   │   └── 5_interface-policies.nac.yaml
│   ├── main.tf
│   ├── terraform.tfvars
│   └── variables.tf
└── 4 - Tenant Policies
    ├── data
    │   └── pseudoco-tenant.nac.yaml
    ├── main.tf
    ├── terraform.tfvars
    └── variables.tf
  ```
## Chi tiết các phân hệ
1 - Node Policies
Đăng ký 2 Leaf Switch và 2 Spine Switch vào APIC.

Cấu hình địa chỉ IP quản trị (Management IP) cho từng thiết bị switch.

2 - Fabric Policies
Cấu hình các thiết lập toàn cục (Global settings).

Cấu hình BGP Route Reflectors.

Thiết lập Banner đăng nhập.

Cấu hình chính sách NTP và DNS.

Khởi tạo VMM Domain (tự động tạo mới VDS trên vCenter).

3 - Access Policies
Khởi tạo VLAN Pool.

Tạo Physical/VMM Domain.

Tạo AAEP (Attachable Access Entity Profile).

Cấu hình Interface Policies, Policy Groups và gán vào các cổng giao tiếp (Interfaces).

4 - Tenant Policies
Khởi tạo Tenant mới.

Cấu hình VRF và các Bridge Domains (BD).

Khởi tạo Application Profiles, EPGs và ESGs.

Cấu hình Contracts và Filters để kiểm soát luồng lưu lượng.
