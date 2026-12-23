# OSDI 為什麼筆記

### 2026-11-17｜DAIF 與 IRQ handler 裡的開關時機
- A：DAIF 是 CPU 身上的 4 個開關，1 = 擋住、0 = 放行；Lab3 主要用 I（IRQ）。擋住時裝置的燈照樣亮，訊號一直等（pending），一放行就立刻進 handler。燈只會因為「原因被消除」才熄（timer：到期時間改到未來；UART：字被讀走），DAIF 怎麼改都不會讓燈熄。
- A：進 handler 時，硬體把 DAIF 存進 SPSR_EL1、被打斷的位址存進 ELR_EL1，再把 DAIF 設成 1111、切到 EL1；eret 照這兩個暫存器還原 DAIF、切回 EL0、跳回去。
- A：Basic 的 handler 全程 I = 1，不會巢狀，所以不用自己存 ELR/SPSR，也不用擋回。Advanced 2 的固定順序：存 ELR/SPSR → 讓裝置的燈熄掉 → 放進佇列 → unmask → 執行佇列 → 擋回 I = 1 → 放回 ELR/SPSR → eret。
- A：local_irq_save/restore 用在「平常程式和 handler 都會改」的資料；restore 要還原原值，不能直接打開，否則從 handler 裡呼叫時會提早打開。
- A：msr daifset, #2 是在 CPU 這一端擋住所有 IRQ，會被 unmask 取消；讓 timer 的燈熄掉是在裝置那一端，只影響 timer，unmask 碰不到它。所以 Advanced 2 在 unmask 前要先讓裝置的燈熄掉。
- 層級／關鍵檔案：硬體規定（DAIF、SPSR_EL1/ELR_EL1、eret）、Lab 要求（Advanced 2 要在 EL1 打開中斷）／Kernel/exception.c irq_routing、local_irq_save/restore；Kernel/exception_table.S el0_irq_entry、el1_irq_entry

### 2026-11-18｜為什麼要另外有 Disable IRQs 1 暫存器？
- A：Enable IRQs 1（irq_base+0x10）是「寫 1 才打開、寫 0 沒有效果」，沒辦法拿來關線；要關 AUX 必須對 Disable IRQs 1（irq_base+0x1C）只寫 1<<29，不要先讀出來再 OR（會把其他已開的線一起關掉）。
- 為何設計成 set／clear 兩個暫存器（因果鏈）：
  1. 普通可讀寫暫存器：寫進去的 32 個 bit 全部生效，寫 0 就會清掉。想開只寫 1<<29 → 其他 bit 被清掉；想關只寫 ~(1<<29) → 其他 31 條線全被打開。
  2. 所以只想改 1 個 bit，就得先讀出其他 31 個 bit（讀→改→寫）。uart.c:202-204 就是這三步，|= 只是中間「改變數」那步。
  3. 讀和寫之間有空檔，中斷插隊改了別的 bit，寫回時會被蓋掉；要安全就得關中斷包起來。
  4. set／clear 分開、寫 0 沒效果 → 只寫要動的 bit、不用讀、沒有空檔、不用關中斷。用一點硬體換掉軟體的保護成本。
  - Broadcom 文件沒寫設計理由；同模式還有 GPIO 的 GPSET／GPCLR、ARM GIC 的 ISENABLER／ICENABLER。
- 層級／關鍵檔案：硬體規定／Driver/uart.c:25、:112、:202
