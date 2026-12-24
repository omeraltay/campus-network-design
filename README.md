# Campus network design
**Design study · Fictional campus** | [Türkçe](#türkçe)

Three buildings share two core switches. Each building uses two physically separate fiber routes. Solid lines follow the west duct and dotted lines follow the east duct.

```mermaid
graph TD
  W[West core] --- E[East core]
  W --- L[Library]
  W --- S[Science]
  W --- A[Administration]
  E -.- L
  E -.- S
  E -.- A
```

### Capacity under failure

| Building | Peak demand | Each uplink | Load after one route fails |
|---|---:|---:|---:|
| Library | 4 Gbps | 10 Gbps | 40% |
| Science | 8 Gbps | 10 Gbps | 80% |
| Administration | 2 Gbps | 10 Gbps | 20% |

A surviving core must carry up to 14 Gbps of simultaneous outbound demand. At a planning ceiling of 70%, reserve at least 20 Gbps upstream per core. Science exceeds the ceiling in degraded mode. Upgrade both Science paths to 25 Gbps to bring that load to 32%.

### Acceptance plan

1. Verify separate building entrances, splice enclosures, power feeds and duct routes against the fictional design. A shared trench defeats path diversity.
2. In a lab, isolate the west route and measure time to restore forwarding, packet loss and peak utilization. Repeat for the east route.
3. Require recovery within five seconds and utilization below 70% after convergence. Retest with the Science upgrade. These are proposed targets.
4. Confirm guest devices retain internet access while administrative services stay isolated. Restore both routes and confirm stable forwarding.

### Türkçe
Bu kurgusal tasarımda her bina iki ayrı fiziksel güzergâhla iki merkez anahtarına bağlanır. Tek güzergâh kaybında fen binasının kalan hattı %80 doluluğa ulaşır. Her iki hattın 25 Gbps kapasiteye çıkarılması bu oranı %32’ye düşürür. Laboratuvar kabul ölçütleri beş saniye içinde toparlanma ve %70’in altında hat kullanımıdır. Gerçek kampüs verisi kullanılmamıştır.
