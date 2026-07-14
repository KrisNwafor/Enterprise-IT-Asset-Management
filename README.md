<div align="center">

# 💻 Enterprise IT Asset Management (ITAM)

### Corporate Device Life Cycle Tracking with Third-Party API Integration

[![Platform](https://img.shields.io/badge/Platform-ASP.NET%20Core%20Web%20API-512BD4?style=for-the-badge&logo=.net&logoColor=white)](https://dotnet.microsoft.com/en-us/apps/aspnet)
[![Integration](https://img.shields.io/badge/Integration-Xurrent%20API-00C851?style=for-the-badge)](https://github.com/KrisNwafor/Enterprise-IT-Asset-Management)
[![Database](https://img.shields.io/badge/Database-SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)](https://github.com/KrisNwafor/Enterprise-IT-Asset-Management)

*A secure corporate portal serving as the single source of truth for hardware deployments, incident mappings, and lifecycle analytics.*

</div>

---

## 📊 Platform Showcase

<div align="center">
  <img src="assets/itam-dashboard.png" width="800" alt="ITAM Dashboard"/>
</div>

---

## 🚀 Key Features

This enterprise platform integrates internal asset inventories with third-party service desks:

| Feature | Description |
|---|---|
| 📡 **Xurrent API Integration** | Real-time bi-directional synchronization of incidents, requests, and device assignments |
| 🛡️ **Centralized Audit Log** | Comprehensive history of device lifecycle movements (Allocated, Repaired, Retired, Stolen) |
| 💻 **Device Diagnostics** | Detailed hardware tracking per host (specs, OS version, location, purchase date) |
| 👥 **User Device History** | Complete auditing of which device was assigned to which corporate employee over time |
| 🛠️ **Repair & Stopgap Tracking** | Active management of spare parts inventory, repair vendors, and temporary replacement devices |
| 🚨 **Stolen / Missing Reports** | Automated incident trigger flow to flag missing assets and notify security teams |
| 📈 **IT Analytics Engine** | Real-time reporting on device replacement cycle estimates, incident recurrence rates, and asset utilization |

---

## 🏗️ System Architecture

```
                    ┌────────────────────────────────────────┐
                    │            Angular Frontend            │
                    │         (IT Operations Team)           │
                    └───────────────────┬────────────────────┘
                                        │
                                        │ REST / JSON
                                        ▼
                    ┌────────────────────────────────────────┐
                    │        ASP.NET Core Web API            │
                    │          (ITAM Core Engine)            │
                    └───────────┬──────────────────┬─────────┘
                                │                  │
           Queries / Mutations  │                  │  HTTP Clients / Webhooks
                                ▼                  ▼
                    ┌───────────────┐      ┌───────────────┐
                    │  SQL Server / │      │  Xurrent API  │
                    │   PostgreSQL  │      │  Service Desk │
                    └───────────────┘      └───────────────┘
```

---

## 🛠️ Tech Stack

- **Backend Framework**: ASP.NET Core (.NET 8.0) C#
- **Database Engine**: Microsoft SQL Server / Entity Framework Core (Entity migrations)
- **External Integration**: HttpClient factory pattern interfacing with Xurrent API endpoints using cursor pagination
- **Security & RBAC**: Policy-based access controls dividing standard staff portal views from operational ITAM admins

---

## 🔌 API Design Examples (Asset Actions)

```http
GET  /api/devices               # Fetch corporate devices list (filterable)
GET  /api/xurrent/incidents     # Get active incidents list synced from Xurrent
POST /api/maintenance/schedule   # Create repair ticket and mark device offline
POST /api/stolen-report         # Report stolen device and create target log entry
```

---

## 🛡️ Sample API Controller Structure (.NET C# Mockup)

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ITAM.Api.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class XurrentController : ControllerBase
    {
        private readonly IXurrentService _xurrentService;

        public XurrentController(IXurrentService xurrentService)
        {
            _xurrentService = xurrentService;
        }

        [HttpPost("sync-device/{deviceId}")]
        public async Task<IActionResult> SyncDeviceToXurrent(int deviceId)
        {
            try
            {
                var result = await _xurrentService.SyncDeviceDetailsAsync(deviceId);
                if (result.IsSuccess)
                {
                    return Ok(new { message = "Device synchronized to Xurrent CMDB." });
                }
                return BadRequest(new { error = result.ErrorMessage });
            }
            catch (Exception ex)
            {
                return StatusCode(500, new { error = ex.Message });
            }
        }
    }
}
```

---

## 👨‍💻 About the Developer

Built by **Christopher Nwafor**.

[![GitHub](https://img.shields.io/badge/GitHub-KrisNwafor-181717?style=for-the-badge&logo=github)](https://github.com/KrisNwafor)
