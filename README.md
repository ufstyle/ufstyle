<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:000000,100:00FFA3&height=210&text=NEL%20STORE&fontSize=68&fontColor=00FFA3&animation=fadeIn&fontAlignY=45&desc=private%20external%20tooling%20%E2%80%A2%20since%202024&descAlignY=66&descSize=16" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&pause=1100&color=00FFA3&center=true&vCenter=true&width=660&lines=NEL+STORE+%2F%2F+private+external+tooling;user-mode+read-only+%E2%80%A2+no+injection+%E2%80%A2+no+driver;auto-lock+on+patch+%E2%80%A2+verified+offsets+before+release" alt="NEL STORE" />

<br/>

<img src="https://img.shields.io/badge/STATUS-UNDETECTED-00FFA3?style=for-the-badge&labelColor=0D0D0D&logo=shield&logoColor=00FFA3" />
<img src="https://img.shields.io/badge/LOADER-v1.0.9-00FFA3?style=for-the-badge&labelColor=0D0D0D&logo=semver&logoColor=00FFA3" />
<img src="https://img.shields.io/badge/MODE-EXTERNAL%20ONLY-00FFA3?style=for-the-badge&labelColor=0D0D0D" />
<img src="https://img.shields.io/badge/ACCESS-PRIVATE-00FFA3?style=for-the-badge&labelColor=0D0D0D" />

</div>

---

## `>` SERVICE STATUS

| | module | scope | architecture | status | build | updated |
|:-:|:--|:--|:--|:-:|:-:|:-:|
| 🎯 | **fivem-cmd** | esp · skeleton · aimbot · trigger · vehicle info | external / user-mode | 🟢 `UNDETECTED` | `v1.0.9` | `2026-12-14` |
| 🛡 | **fivem-hwid** | clean machine fingerprint & trace reset | standalone utility | 🟢 `OPERATIONAL` | `v2.3.1` | `2026-12-10` |
| 🎮 | **multi-suite** | unified loader for all supported titles | external / user-mode | 🟢 `UNDETECTED` | `v1.0.9` | `2026-12-14` |
| 🔓 | **account recovery** | manual case review & clean-environment setup | private service | 🟡 `LIMITED` | `—` | `on-demand` |

<sub>สถานะอัปเดตตาม build ล่าสุด · ระบบจะล็อก loader อัตโนมัติทันทีเมื่อเกมมี patch ใหม่ จนกว่าจะตรวจ offset เสร็จ 100%</sub>

---

## `>` ARCHITECTURE & SAFETY

<table>
<tr>
<td width="50%" valign="top">

**🔒 Strict External (Read-Only)**
Reads game state strictly via external memory reads. Zero DLL injection, zero `WriteProcessMemory` into protected regions, and no unsigned kernel drivers left on disk.

**🛡️ Patch-Guard Auto-Lock**
Whenever a target game pushes an update, the loader automatically pauses sessions until offsets and structures are re-dumped and verified on test builds.

**🖱️ Humanized `SendInput` Pipeline**
Aim & trigger operate strictly through smoothed mouse delta curves. No direct view-angle writes or memory-level recoil tampering.

</td>
<td width="50%" valign="top">

**🧬 Per-Session Loader Builds**
Unique build signatures per distribution with clean exit cleanup — no startup services, no lingering temp files, no background hooks.

**🧠 In-House Offset Maintenance**
Every offset and entity chain is maintained and verified internally against live game builds rather than pasted from public dumps.

**🔑 Hardware-Bound Licensing**
Strict 1:1 HWID binding with server-side heartbeat verification and controlled reset windows to prevent key leaks and signature abuse.

</td>
</tr>
</table>

---

## `>` LOADER WORKFLOW & ENVIRONMENT

```ini
$ nel-loader.exe --auth
  ├─ [1/4] verifying build signature & server heartbeat   ... OK
  ├─ [2/4] checking target game version against offsets   ... MATCH (v1.0.9)
  ├─ [3/4] validating hardware fingerprint (HWID)         ... OK
  └─ [4/4] waiting for game process (read-only attach)    ... READY
```

```yaml
os:          Windows 10 / 11 (x64, up to 24H2)
footprint:   single portable .exe (~40 MB RAM, no installer)
persistence: none (cleans up completely on exit)
antivirus:   add loader directory to exclusions (heuristic flag from external memory read)
```

---

## `>` TRANSPARENCY & TRACK RECORD

<div align="center">

<img src="https://img.shields.io/badge/ACTIVE_SINCE-2024-00FFA3?style=flat-square&labelColor=0D0D0D" />
<img src="https://img.shields.io/badge/UPTIME-99.9%25-00FFA3?style=flat-square&labelColor=0D0D0D" />
<img src="https://img.shields.io/badge/PATCH_TURNAROUND-%3C%201%20HR-00FFA3?style=flat-square&labelColor=0D0D0D" />
<img src="https://img.shields.io/badge/SUPPORT-TH%20%2F%20EN-00FFA3?style=flat-square&labelColor=0D0D0D" />

</div>

<details open>
<summary><b>▸ changelog / patch log</b></summary>

<br/>

```text
[2026-12-14]  v1.0.9  · offsets re-mapped after game update · verified clean
[2026-12-07]  v1.0.8  · fivem build bump · 38 min maintenance lock · back online
[2026-11-30]  v1.0.7  · overlay renderer rewrite · lower cpu overhead & sharper esp
[2026-11-18]  v1.0.6  · improved sendinput smoothing curve & config profiles
```

</details>

<details>
<summary><b>▸ policy & operational rules</b></summary>

<br/>

- คีย์ทุกชุดผูกกับ **HWID 1 เครื่อง** เพื่อรักษาความปลอดภัยของ build
- ไม่อนุญาตให้แชร์ไฟล์ loader, แชร์คีย์ หรือ reverse engineer — หากตรวจพบระบบระงับสิทธิ์อัตโนมัติ
- หากเกมอัปเดตระหว่างใช้งาน ระบบจะหยุด loader ชั่วคราวและชดเชยเวลาตามระยะเวลาปิดปรับปรุงจริง
- การเล่นแบบโจ่งแจ้ง (rage / server-side report) ไม่อยู่ในขอบเขตความรับผิดชอบของตัวซอฟต์แวร์
- สงวนสิทธิ์ให้บริการเฉพาะผู้ใช้งานที่ผ่านช่องทางยืนยันตัวตนของทางร้านเท่านั้น

</details>

<details>
<summary><b>▸ technical faq</b></summary>

<br/>

**ทำไมถึงเน้น External อย่างเดียว?**
ลดความเสี่ยงจากการถูกตรวจจับในระดับ memory/process และไม่ทิ้ง kernel driver หรือไฟล์ระบบค้างไว้ในเครื่องหลังปิดโปรแกรม

**เกมอัปเดตแล้วต้องทำยังไง?**
ไม่ต้องตั้งค่าใหม่ — loader จะแจ้งสถานะ maintenance อัตโนมัติ และเปิดให้ใช้งานอีกครั้งทันทีที่อัปเดต offset เสร็จ

**ทำไม Antivirus ถึงแจ้งเตือนตัว loader?**
ตัวโปรแกรมมีการอ่าน memory ข้ามโปรเซสและผ่านการ protect binary เพื่อป้องกันการแคร็ก จึงติด heuristic ของ AV ทั่วไป แนะนำให้ exclude โฟลเดอร์ก่อนรัน

**คีย์เริ่มนับเวลาตอนไหน?**
นับตั้งแต่ครั้งแรกที่ activate บนเครื่อง ไม่นับตั้งแต่วันที่รับคีย์

</details>

---

<div align="center">

<sub><b>NEL STORE</b> · private external tooling · verified builds only · 2026</sub>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00FFA3,100:000000&height=85&section=footer" width="100%" />

</div>
