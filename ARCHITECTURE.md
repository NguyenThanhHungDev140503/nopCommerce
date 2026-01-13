# Kiến trúc dự án nopCommerce (tổng hợp)

Tài liệu này tổng hợp kiến trúc dự án dựa trên cấu trúc solution và mô tả trong repo.

## Tổng quan kiến trúc

nopCommerce sử dụng kiến trúc phân tầng, tách biệt rõ ràng giữa:

- **Libraries**: các lớp lõi (core), truy cập dữ liệu (data), và dịch vụ nghiệp vụ (services).
- **Presentation**: lớp giao diện web và framework hỗ trợ.
- **Plugins**: mở rộng chức năng theo module.
- **Tests**: kiểm thử.

## Sơ đồ kiến trúc (Mermaid)

```mermaid
flowchart TB
    subgraph Presentation
        NopWeb["Nop.Web (Web App)"]
        NopWebFramework["Nop.Web.Framework"]
    end

    subgraph Libraries
        NopCore["Nop.Core (Domain/Core)"]
        NopData["Nop.Data (Data Access)"]
        NopServices["Nop.Services (Business Services)"]
    end

    subgraph Plugins
        PluginPayments["Payments Plugins"]
        PluginShipping["Shipping Plugins"]
        PluginWidgets["Widgets Plugins"]
        PluginAuth["External Auth Plugins"]
        PluginMisc["Misc Plugins"]
    end

    subgraph Tests
        NopTests["Nop.Tests"]
    end

    NopWeb --> NopWebFramework
    NopWeb --> NopServices
    NopWebFramework --> NopServices

    NopServices --> NopData
    NopServices --> NopCore
    NopData --> NopCore

    PluginPayments --> NopServices
    PluginShipping --> NopServices
    PluginWidgets --> NopServices
    PluginAuth --> NopServices
    PluginMisc --> NopServices

    NopTests --> NopServices
    NopTests --> NopData
    NopTests --> NopCore
```

## Thành phần chính trong solution

### Libraries (Core/Data/Services)

- **Nop.Core**: lớp domain và nền tảng.
- **Nop.Data**: truy cập dữ liệu.
- **Nop.Services**: logic nghiệp vụ.

### Presentation

- **Nop.Web**: ứng dụng web chính.
- **Nop.Web.Framework**: framework hỗ trợ cho web layer.

### Plugins

- Payments: `Nop.Plugin.Payments.*`
- Shipping: `Nop.Plugin.Shipping.*`
- Widgets: `Nop.Plugin.Widgets.*`
- External Auth: `Nop.Plugin.ExternalAuth.*`
- Misc: `Nop.Plugin.Misc.*`

### Tests

- **Nop.Tests**: kiểm thử cho các lớp nền tảng và dịch vụ.

## Luồng phụ thuộc tổng quát

- Presentation phụ thuộc vào Services (và Framework hỗ trợ).
- Services phụ thuộc vào Data và Core.
- Data phụ thuộc vào Core.
- Plugins thường phụ thuộc vào Services để mở rộng hành vi.
- Tests nhắm vào Core/Data/Services.
