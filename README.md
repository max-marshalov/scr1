# lab-scr1_sim

Ознакомиться с возможностями настройки архитектуры системы команд, обработкой
исключений/прерываний и принципами работы сборщика программ.

## Вариант задания

Вариант задания |
--------------- |
 Вид исключения - Breakpoint,
 Reset Vector - 0x3200, Trap Vector - 0x5200, обработчик выводит строку "bp exception"|

## Результаты работы
![alt text](<Screenshot from 2025-12-21 01-25-22.png>)
Вывод сообщения

![alt text](image.png)
Адрес trap vector

![alt text](image-1.png)
Адрес reset vector

## Ход работы

В файле `scr1_arch_description.svh` меняем адреса векторов
```svh
parameter bit [`SCR1_XLEN-1:0]          SCR1_ARCH_RST_VECTOR        = 'h3200;            // Reset vector value (start address after reset)
parameter bit [`SCR1_XLEN-1:0]          SCR1_ARCH_MTVEC_BASE        = 'h5200;   
```

В файле линковщика создаем секцию для вывода и назначаем стартовый адрес для ресета

```ld
 .text.init 0x5100 : { 
    FILL(0);
    . = 0x100 - 12;
    SIM_EXIT = .;
    LONG(0x13);
    SIM_STOP = .;
    LONG(0x6F);
    LONG(-1);
    . = 0x100;
    PROVIDE(__TEXT_START__ = .);
    *(.text.init) 
  } >RAM
  
  .text.start 0x3200:{
    PROVIDE(__TEXT_END__ = .);
    PROVIDE(__TEXT_START__ = .);
    *(.text.start)
  } >RAM
```
В файле `riscv_macro.h` модифицируем макрос `RVTEST_CODE_BEGIN`

```c
#define RVTEST_CODE_BEGIN                                               \
        .org 0x60, 0x00;    \
        MSG_TRAP: \
        .string "bp exception.";\
        .section .text.init;                                            \
                                                    \
        .balign  64;                                                    \
        .weak stvec_handler;                                            \
        .weak mtvec_handler;                                            \
trap_vector:                                                            \
        /* test whether the test came from pass/fail */                 \
        lui a6, 0xf0000;\
        la a7, MSG_TRAP;\
next:           \
        lb a5, 0(a7);\
        beq a5, x0, break_loop;\
        sw a5, 0(a6);\
        addi a7, a7, 1;\
        jal x0,next;\
break_loop:\
        csrr a4, mcause;                                                \
        li a5, CAUSE_USER_ECALL;                                        \
        beq a4, a5, _report;                                            \
        li a5, CAUSE_SUPERVISOR_ECALL;                                  \
        beq a4, a5, _report;                                            \
        li a5, CAUSE_MACHINE_ECALL;                                     \
        beq a4, a5, _report;                                            \
        /* if an mtvec_handler is defined, jump to it */                \
        la a4, mtvec_handler;                                           \
        beqz a4, 1f;                                                    \
        jr a4;                                                          \
        /* was it an interrupt or an exception? */                      \
1:      csrr a4, mcause;                                                \
        bgez a4, handle_exception;                                      \
        INTERRUPT_HANDLER;                                              \
handle_exception:                                                       \
       /**/                                               \
other_exception:                                                        \
        /* some unhandlable exception occurred */                       \
        li   a0, 0x1;                                                   \
_report:                                                                \
        j sc_exit;                                                      \
        .balign  64;                                                    \
        .globl _start;                                                  \
        .section .text.start;\
_start:                                                                 \
        RISCV_MULTICORE_DISABLE;                                        \
        /*INIT_SPTBR;*/                                                 \
        /*INIT_PMP;*/                                                   \
        DELEGATE_NO_TRAPS;                                              \
        li TESTNUM, 0;                                                  \
        la t0, trap_vector;                                             \
        csrw mtvec, t0;                                                 \
        CHECK_XLEN;                                                     \
        /* if an stvec_handler is defined, delegate exceptions to it */ \
        la t0, stvec_handler;                                           \
        beqz t0, 1f;                                                    \
        csrw stvec, t0;                                                 \
        li t0, (1 << CAUSE_LOAD_PAGE_FAULT) |                           \
               (1 << CAUSE_STORE_PAGE_FAULT) |                          \
               (1 << CAUSE_FETCH_PAGE_FAULT) |                          \
               (1 << CAUSE_MISALIGNED_FETCH) |                          \
               (1 << CAUSE_USER_ECALL) |                                \
               (1 << CAUSE_BREAKPOINT);                                 \
        csrw medeleg, t0;                                               \
        csrr t1, medeleg;                                               \
        bne t0, t1, other_exception;                                    \
1:      csrwi mstatus, 0;                                               \
        init;                                                           \
        EXTRA_INIT;                                                     \
        EXTRA_INIT_TIMER;                                               \
        la t0, _run_test;                                               \
        csrw mepc, t0;                                                  \
        csrr a0, mhartid;                                               \
        mret;                                                           \
        .section .text;                                                 \
_run_test:
```