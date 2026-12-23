# OSDI 進度

## 目前位置
Lab3｜先讓系統穩定｜l3-03 修卡死：已找到原因（UART 中斷線沒在裝置端 mask → 無限巢狀 IRQ），等使用者修 uart.c／exception.c

## 需求狀態
| ID | 需求（白話） | 狀態：未開始／進行中／完成 |
|---|---|---|

## 已學概念
- 2026-11-17｜DAIF｜CPU 身上的 4 個中斷開關，1 = 擋住、0 = 放行；擋住時訊號會一直等，放行就立刻進 handler
- 2026-11-17｜先關裝置的中斷再開總開關｜裝置的燈亮是因為硬體條件成立（UART：接收暫存器有字）；不先讓燈熄掉就 unmask，會立刻又進同一個 handler，佇列的工作永遠執行不到

## 卡住待解
- Kernel/exception.c irq_routing 的 UART 分支：unmask 前沒有看到讓 UART 的燈熄掉的程式（審核 Lab3 Advanced 2 時確認）
- Kernel/exception_table.S el1_irq_entry、el0_irq_entry：放回 ELR_EL1/SPSR_EL1 之前沒有擋回 I = 1（審核 Lab3 Advanced 2 時確認）
