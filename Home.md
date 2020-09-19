Welcome to the linux-4.9-tegra wiki!

Branches: 

- public: base branch

backports: physical counter fixes, EL1 physical timer support, userspace irqchip support, non-ISV data abort reporting to userspace

out-of-tree functionality added: reporting IDSR accesses to userspace

- public_rt: base branch and real-time Linux kernel patches on top

things broken: launching VMs _without_ the user-mode irqchip, and r8188eu

`[   36.353785] Unable to handle kernel paging request at virtual address ffffff8011702444`
`[   36.353985] Mem abort info:`
`[   36.354041]   ESR = 0x96000021`
`[   36.354095]   Exception class = DABT (current EL), IL = 32 bits`
`[   36.354200]   SET = 0, FnV = 0`
`[   36.354253]   EA = 0, S1PTW = 0`
`[   36.354305] Data abort info:`
`[   36.354362]   ISV = 0, ISS = 0x00000021`
`[   36.354442]   CM = 0, WnR = 0`
`[   36.354499] swapper pgtable: 4k pages, 39-bit VAs, pgd = ffffff800a0e2000`
`[   36.354605] [ffffff8011702444] *pgd=000000087fffe003, *pud=000000087fffe003, *pmd=000000084116d003, *pte=00e800083f2cc713`
`[   36.354807] Internal error: Oops: 96000021 [#1] PREEMPT SMP`
`[   36.354827] Modules linked in: fuse zram overlay binfmt_misc r8188eu(C) cfg80211 tegra_udrm bluedroid_pm spidev nvgpu ip_tables x_tables`
`[   36.354832] CPU: 1 PID: 6867 Comm: irq/473-xhci-hc Tainted: G        WC      4.9.140-rt93+ #35`
`[   36.354833] Hardware name: Jetson-AGX (DT)`
`[   36.354835] task: ffffffc7c11a9d80 task.stack: ffffffc7bc0f0000`
`[   36.354843] PC is at rt_spin_lock+0x2c/0x60`
`[   36.354845] LR is at 0x0`
`[   36.354846] pc : [<ffffff8008e6673c>] lr : [<0000000000000000>] pstate: 20c00049`
`[   36.354847] sp : ffffffc7bc0f3b10`
`[   36.354858] x29: ffffffc7bc0f3b10 x28: ffffff800be840d0 `
`[   36.354865] x27: ffffff800be840f0 x26: ffffff801170240c `
`[   36.354867] x25: ffffff801170242c x24: ffffff800bd8ca28 `
`[   36.354870] x23: ffffff801170241c x22: ffffff800121fbe4 `
`[   36.354872] x21: ffffff800be840d0 x20: ffffff800be840d0 `
`[   36.354875] x19: ffffff801170242c x18: 0000000000000006 `
`[   36.354878] x17: 0000000000000002 x16: 0000000000000003 `
`[   36.354895] x15: 0000000000000001 x14: 0f05433232363831 `
`[   36.354898] x13: 060424e90d000029 x12: 7d0101a8c00403ff `
`[   36.354901] x11: 01a8c0041c656d6f x10: 0000000000003c00 `
`[   36.354904] x9 : 0000000000001cf0 x8 : ffffff800be8411c `
`[   36.354907] x7 : ffffff800be84116 x6 : 0000000000000000 `
`[   36.354910] x5 : ffffffc78cc9df70 x4 : ffffffc78cc9e0e9 `
`[   36.354912] x3 : ffffffc78cc9df4e x2 : ffffffc7c11a9d80 `
`[   36.354915] x1 : 0000000000000000 x0 : ffffff8011702444 `
`[   36.354916] `
`[   36.354919] Process irq/473-xhci-hc (pid: 6867, stack limit = 0xffffffc7bc0f0000)`
`[   36.354920] Call trace:`
`[   36.354924] [<ffffff8008e6673c>] rt_spin_lock+0x2c/0x60`
`[   36.355000] [<ffffff80011e1478>] recv_func_posthandle+0x1e0/0x8e8 [r8188eu]`
`[   36.355083] [<ffffff80011e209c>] rtw_recv_entry+0x484/0xa48 [r8188eu]`
`[   36.355157] [<ffffff80012086a8>] rtl8188eu_recv_tasklet+0xc8/0x650 [r8188eu]`
`[   36.355163] [<ffffff80080e36dc>] __tasklet_action.isra.4+0x7c/0x128`
`[   36.355166] [<ffffff80080e381c>] tasklet_action+0x44/0x50`
`[   36.355170] [<ffffff80080e3174>] do_current_softirqs+0x1cc/0x3c8`
`[   36.355173] [<ffffff80080e33cc>] __local_bh_enable+0x5c/0x70`
`[   36.355177] [<ffffff800814b46c>] irq_forced_thread_fn+0x7c/0xa8`
`[   36.355180] [<ffffff800814b6d8>] irq_thread+0x110/0x1b0`
`[   36.355183] [<ffffff8008104bd4>] kthread+0xec/0xf0`
`[   36.355187] [<ffffff80080830f0>] ret_from_fork+0x10/0x20`
`[   36.532027] ---[ end trace 0000000000000003 ]---`
