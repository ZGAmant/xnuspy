# xnuspy

![alt text](https://github.com/jsherman212/xnuspy/blob/master/open1_hook.png)

<sup>编译和运行后从内核日志输出 `example/open1_hook.c`</sup>

xnuspy 是一个 pongoOS 模块，它安装了一个新的系统调用 `xnuspy_ctl`，

允许您从用户空间挂钩内核函数。它支持 iOS 13.x、iOS 14.x 和 iOS 15.x 在 checkra1n 0.12.2 及以上版本。不支持 4K 设备。

此模块完全削弱了KTRR/KPP，并使得在EL1中创建RWX内存成为可能。不要在日常开发中使用此功能。

需要 `libusb`: `brew install libusb`

# 编译
运行 `make` 在顶级目录中。它将构建加载器和模块。

### 构建选项
在这些之前添加 `make`.

- `XNUSPY_DEBUG=1`
	- 将xnuspy的调试输出发送到内核日志 (`kprintf`).
- `XNUSPY_SERIAL=1`
	- 发送xnuspy的调试输出到 `IOLog`.
- `XNUSPY_LEAKED_PAGE_LIMIT=n`
	- 设置xnuspy在垃圾回收线程开始释放它们之前允许泄露的页面数。默认值为`64`。更多信息可以在以下位置找到 [Debugging Kernel Panics](#debugging-kernel-panics).
- `XNUSPY_TRAMP_PAGES=n`
	- 设置xnuspy为其蹦床结构保留的页面数。默认为1。更多信息可以在以下位置找到： [Limits](#limits).

`XNUSPY_DEBUG` 和 `XNUSPY_SERIAL` 不要相互依赖。

#使用

在构建好所有内容后，使用checkra1n启动设备进入pongo shell: `/Applications/checkra1n.app/Contents/MacOS/checkra1n -p`

在同一目录下，你构建了加载器和模块，请执行以下操作：
`loader/loader module/xnuspy`. 完成那之后，xnuspy 将执行其操作，几秒钟后您的设备将启动. `loader` 再等待几秒钟后`xnuspy-getkernelv` in case SEPROM needs to be exploited.

# 已知问题

有时我的几部手机在运行checkra1n的KPF后会在“启动”界面卡住。我还没有找出原因，但如果发生这种情况，请再试一次。

另外，如果设备在`bootx`后挂起，请再试一次。最后，在我的iPhone X上运行iOS 13.3.1并将编译的`xnuspy_ctl`代码标记为可执行时，效果有点不稳定，但在我其他手机上100%成功。如果你在执行钩子程序时遇到内核指令检索中止，请再试一次。

# xnuspy_ctl

xnuspy 将修补一个 `enosys` 系统调用，使其指向 `xnuspy_ctl_tramp`。

这是一个小的跳板，它将编译的 `xnuspy_ctl` 代码标记为可执行，并跳转到它。您可以在 `module/el1/xnuspy_ctl/xnuspy_ctl.c` 找到 `xnuspy_ctl` 的实现，在 `example` 目录中找到示例。

在 `include/xnuspy/` 中是 `xnuspy_ctl.h`，这是一个头文件，用于定义 `xnuspy_ctl` 的常量。它旨在包含在所有挂钩内核函数的程序中。

您可以使用`sysctlbyname`来找出哪个系统调用被修补：

```
size_t oldlen = sizeof(long);
long SYS_xnuspy_ctl = 0;
sysctlbyname("kern.xnuspy_ctl_callnum", &SYS_xnuspy_ctl, &oldlen, NULL, 0);
```

这个系统调用接受四个参数，`flavor`、`arg1`、`arg2` 和 `arg3`。

`flavor` 可以是 `XNUSPY_CHECK_IF_PATCHED`、`XNUSPY_INSTALL_HOOK`、`XNUSPY_REGISTER_DEATH_CALLBACK`、`XNUSPY_CALL_HOOKME`、`XNUSPY_CACHE_READ`、`XNUSPY_KREAD`、`XNUSPY_KWRITE` 或 `XNUSPY_GET_CURRENT_THREAD`。

下一个三个参数的含义取决于 `flavor`。

## `XNUSPY_CHECK_IF_PATCHED`

这个存在是为了你可以检查`xnuspy_ctl`是否存在。使用这个风味调用它将导致它返回`999`。其他参数的值将被忽略。

## `XNUSPY_INSTALL_HOOK`

我设计了这种风味以匹配`MSHookFunction`的API。

`arg1`是你想要挂钩的内核函数的*未滑动*地址。如果你提供一个滑动地址，你很可能会崩溃。`arg2`是你ABI兼容的替换函数的指针。`arg3`是`xnuspy_ctl`的指针，用于`copyout`代表原始内核函数的跳板地址。如果你不打算调用原始函数，这可以设置为`NULL`。

## `XNUSPY_REGISTER_DEATH_CALLBACK`

此选项允许您注册一个可选的“死亡回调”，当您的钩子程序退出时，xnuspy会调用此函数。这给了您一个清理从内核钩子创建的任何内容的机会。如果您创建了任何内核线程，您会在这个函数中告诉它们终止。

您的回调函数不是异步调用的，所以如果您阻塞，您将阻止

xnuspy的垃圾回收线程执行。

`arg1` 是指向您的回调函数的指针。其他参数的值将被忽略。

##`XNUSPY_CALL_HOOKME`

`hookme` 是一个小的汇编存根，xnuspy 通过 xnuspy 缓存导出供您挂钩。使用此风味调用 `xnuspy_ctl` 将导致调用 `hookme`，为您提供一个轻松获取内核代码执行的方法，而无需挂钩实际的内核函数。

`arg1` 是在调用 `hookme` 时传递给它的参数。这可以是 `NULL`。

## `XNUSPY_CACHE_READ`

这个功能允许您从xnuspy缓存中读取。它包含许多有用的内容，如`kprintf`、`current_proc`、`kernel_thread_start`、一些libc函数以及内核滑动，这样您就无需自己寻找它们。要查看完整的缓存ID列表，请查看`example/xnuspy_ctl.h`。

`arg1`是`xnuspy_ctl.h`中定义的缓存ID之一，而`arg2`是`xnuspy_ctl`的指针，用于将您请求的地址或值`copyout`。

其他参数的值将被忽略。

## `XNUSPY_KREAD`

这个版本提供了一个从用户空间读取内核内存的简单方法，无需tfp0。

`arg1`是内核虚拟地址，`arg2`是用户空间缓冲区的地址，`arg3`是该用户空间缓冲区的大小。将从`arg1`写入`arg3`字节到`arg2`。

## `XNUSPY_KWRITE`

这个版本提供了一个简单的方法，从用户空间写入内核内存而不需要tfp0。

`arg1`是内核虚拟地址，`arg2`是用户空间缓冲区的地址，`arg3`是该用户空间缓冲区的大小。将从`arg2`写入`arg3`字节到`arg1`。

## `XNUSPY_GET_CURRENT_THREAD`

此版本为用户空间提供调用线程的内核地址。

`arg1` 是 `xnuspy_ctl` 的指针，用于 `copyout` `current_thread` 的返回值。其他参数的值被忽略。

### 错误

对于除 `XNUSPY_CHECK_IF_PATCHED` 之外的所有版本，成功时返回 `0`。

出错时返回 `-1` 并设置 `errno`。`XNUSPY_CHECK_IF_PATCHED` 不返回任何错误。使用 XNU 的 `mach_to_bsd_errno` 将 `kern_return_t` 转换为适当的 `errno`。

#### Errors Pertaining to `XNUSPY_INSTALL_HOOK`
`errno` is set to...
- `EEXIST` if:
  - A hook already exists for the unslid kernel function denoted by `arg1`.
- `ENOMEM` if:
  - `unified_kalloc` returned `NULL`.
- `ENOSPC` if:
  - There are no free `xnuspy_tramp` structs, a data structure internal to
xnuspy. This shouldn't happen unless you're hooking hundreds of kernel functions
*at the same time*. If you need more function hooks, check out [Limits](#limits).
- `ENOTSUP` if:
  - The caller is not from a Mach-O executable or dynamic library.
- `ENOENT` if:
  - `mh_for_addr` was unable to determine the Mach-O header corresponding to
`arg2` inside the caller's address space.
- `EFAULT` if:
  - The determined Mach-O header is not actually a Mach-O header. This will probably
never happen.
- `EIO` if:
  - `mach_make_memory_entry_64` did not return a memory entry for the entirety
of the determined Mach-O header's `__TEXT` and `__DATA` segments.

`errno` also depends on the return value of `vm_map_wire_external`,
`mach_vm_map_external`, `mach_make_memory_entry_64`, `copyin`, `copyout`, and
if applicable, the one-time initialization function.

If this flavor returns an error, the target kernel function was not hooked.
If you passed a non-`NULL` pointer for `arg3`, it may or may not have been
initialized. It's unsafe to use if it was.

#### Errors Pertaining to `XNUSPY_REGISTER_DEATH_CALLBACK`
`errno` is set to...
- `ENOENT` if:
  - The calling process hasn't hooked any kernel functions.

If this flavor returns an error, your death callback was not registered.

#### Errors Pertaining to `XNUSPY_CALL_HOOKME`
`errno` is set to...
- `ENOTSUP` if:
  - `hookme` is too far away from the memory containing the `xnuspy_tramp`
structures. This is determined inside of pongoOS, and can only happen if
xnuspy had to fallback to unused code already inside of the kernelcache.
In this case, calling `hookme` would almost certainly cause a kernel panic,
and you'll have to figure out another kernel function to hook.

If this flavor returns an error, `hookme` was not called.

#### Errors Pertaining to `XNUSPY_CACHE_READ`
`errno` is set to...
- `EINVAL` if:
  - The constant denoted by `arg1` does not represent anything in the cache.
  - `arg1` was `IO_LOCK`, but the kernel is iOS 14.4.2 or below or iOS 15.x.
  - `arg1` was `IPC_OBJECT_LOCK`, but the kernel is iOS 15.x.
  - `arg1` was `IPC_PORT_RELEASE_SEND`, but the kernel is iOS 14.5 or above.
  - `arg1` was `IPC_PORT_RELEASE_SEND_AND_UNLOCK`, but the kernel is iOS 14.4.2 or below.
  - `arg1` was `KALLOC_CANBLOCK`, but the kernel is iOS 14.x or above.
  - `arg1` was `KALLOC_EXTERNAL`, but the kernel is iOS 13.x.
  - `arg1` was `KFREE_ADDR`, but the kernel is iOS 14.x or above.
  - `arg1` was `KFREE_EXT`, but the kernel is iOS 13.x.
  - `arg1` was `PROC_REF`, but the kernel is iOS 14.8 or below.
  - `arg1` was `PROC_REF_LOCKED`, but the kernel is iOS 15.x.
  - `arg1` was `PROC_RELE`, but the kernel is iOS 14.8 or below.
  - `arg1` was `PROC_RELE_LOCKED`, but the kernel is iOS 15.x.
  - `arg1` was `VM_MAP_UNWIRE`, but the kernel is iOS 15.x.
  - `arg1` was `VM_MAP_UNWIRE_NESTED`, but the kernel is iOS 14.8 or below.

`errno` also depends on the return value of `copyout` and if applicable, the
return value of the one-time initialization function.

If this flavor returns an error, the pointer you passed for `arg2` was not
initialized.

#### Errors Pertaining to `XNUSPY_KREAD` and `XNUSPY_KWRITE`
`errno` is set to...
- `EFAULT` if:
  - Address translation failed for `arg1` or `arg2`. If you compiled with
`XNUSPY_DEBUG=1`, a message about it is printed to the kernel log.

If this flavor returns an error, kernel memory was not read/written.

#### Errors Pertaining to `XNUSPY_GET_CURRENT_THREAD`
If `copyout` fails, `errno` is set to its return value.

# Important Information

### Common Pitfalls
While writing replacement functions, it was easy to forget that I was writing
kernel code. Here's a couple things to keep in mind when you're writing hooks:

- *You cannot execute any userspace code that lives outside your program's
`__TEXT` segment*. You will panic if, for example, you accidentally call `printf`
instead of `kprintf`. You need to re-implement any libc function you want to call
if that function is not already available via `XNUSPY_CACHE_READ`.
You can create function pointers to other kernel functions and call those, though.
- *Many macros commonly used in userspace code are unsafe for the kernel.* For
example, `PAGE_SIZE` expands to `vm_page_size`, not a constant. You need to
disable PAN (on A10+, which I also don't recommend doing) before reading this 
variable or you will panic.
- *Make sure to compile your code with `-fno-stack-protector` and `-D_FORTIFY_SOURCE=0`* In some cases,
the device will have to read `___stack_chk_guard` by dereferencing another userspace
pointer, which will panic on A10+.
- *Just to be safe, don't compile your hook programs with compiler optimizations.*

Skimming https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/style/style.html is also recommended.

### Debugging Kernel Panics
Bugs are inevitable when writing code, so eventually you're going to cause a
kernel panic. A panic doesn't necessarily mean there's a bug with xnuspy, so
before opening an issue, please make sure that you still panic when you do
nothing but call the original function and return its value (if needed). If
you still panic, then it's likely an xnuspy bug (and please open an issue),
but if not, there's something wrong with your replacement.

Since xnuspy does not actually redirect execution to EL0 pages, debugging
a panic isn't as straightforward. Open up `module/el1/xnuspy_ctl/xnuspy_ctl.c`,
and right before the only call to `kwrite_instr` in `xnuspy_install_hook`,
add a call to `IOSleep` for a couple seconds. This is done to make sure there's
enough time before the device panics for logs to propagate. Re-compile xnuspy with
`XNUSPY_DEBUG=1 make -B` and load the module again. After loading the module,
if you haven't already, compile `klog` from `klog/`. Upload it to your device
and do `stdbuf -o0 ./klog | grep shared_mapping_kva`. Run your hook program again
and watch for a line from `klog` that looks like this:

`shared_mapping_kva: dist 0x7af4 uaddr 0x104797af4 umh 0x104790000 kmh 0xfffffff00c90c000`

If you're installing more than one hook, there will be more than one occurrence.
In that case, `dist` and `uaddr` will vary, but `umh` and `kmh` won't. `kmh`
points to the beginning of the kernel's mapping of your program's `__TEXT` segment.
Throw your hook program into your favorite disassembler and rebase it so its Mach-O
header is at the address of `kmh`. For IDA Pro, that's `Edit -> Segments -> Rebase
program...` with `Image base` bubbled. After your device panics and reboots again,
if there are addresses which correspond to the kernel's mapping of your replacement
in the panic log, they will match up with the disassembly. If there are none, then
you probably have some sort of subtle memory corruption inside your replacement.

xnuspy also has no way of knowing if a kernel thread is still executing (or will
execute) on the kernel's mapping of your program's `__TEXT` segment after your
hooks are uninstalled. One of the things xnuspy does to deal with this is to not
deallocate this mapping immediately after your hook program dies. Instead, it's
added to the end of a queue. Once xnuspy's garbage collection thread notices a
set limit has been exceeded regarding how many pages worth of mappings are held
in that queue, it will start to deallocate from the front of the queue and will
continue until that limit is no longer exceeded. By default, this limit is 1 MB,
or 64 pages.

While this does help enormously, the larger the `__TEXT` and `__DATA` segments
of your hook program become, the less likely xnuspy wins this race. If you are
panicking regularly and have a somewhat large hook program, try increasing
this limit by adding `XNUSPY_LEAKED_PAGE_LIMIT=n` before `make`. This will set
this limit to `n` pages rather than 64.

### Limits
xnuspy reserves one page of static kernel memory before XNU boots for its `xnuspy_tramp`
structs, letting you simultaneously hook around 225 kernel functions. If you want
more, you can add `XNUSPY_TRAMP_PAGES=n` before `make`. This will tell xnuspy to
reserve `n` pages of static memory for `xnuspy_tramp` structures. However, if
xnuspy has to fall back to unused code already inside the kernelcache, then this
is ignored. When this happens is detailed in [How It Works](#how-it-works).

### Logging
For some reason, logs from `os_log_with_args` don't show up in the stream
outputted from the command line tool `oslog`. Logs from `kprintf` don't
make it there either, but they *can* be seen with `dmesg`. However, `dmesg`
isn't a live feed, so I wrote `klog`, a tool which shows `kprintf` logs
in real time. Find it in `klog/`. I strongly recommend using that instead
of spamming `dmesg` for your `kprintf` messages.

If you get `open: Resource busy` after running `klog`, run this command
`launchctl unload /System/Library/LaunchDaemons/com.apple.syslogd.plist`
and try again.

Unfortunately, you won't be able to see any `NSLog`'s if
`atm_diagnostic_config=0x20000000` is set in XNU's bootargs. `klog` depends
on this boot argument being present. If you want `NSLog` back, remove that
boot argument from `pongo_send_command` inside `loader.c`.

### Hook Uninstallation
xnuspy will manage this for you. Once a process exits, all the kernel hooks
that were installed by that process are uninstalled within a second or so.

### Hookable Kernel Functions
Most function hooking frameworks have some minimum length that makes a given
function hookable. xnuspy has this limit *only* if you plan to call the original
function *and* the first instruction of the hooked function is not `B`. In this
case, the minimum length is eight bytes. Otherwise, there is no minimum length.

xnuspy uses `X16` and `X17` for its trampolines, so kernel functions which
expect those to persist across function calls cannot be hooked (there aren't
many which expect this). If the function you want to hook begins with `BL`,
and you intend to call the original, you can only do so if executing the
original function does not modify `X17`.

### Thread-safety
`xnuspy_ctl` will perform one-time initialization the first time it is called
after a fresh boot. This is the only part of xnuspy which is raceable since
I can't statically initialize the read/write lock I use. After the first call
returns, any future calls are guarenteed to be thread-safe.

# How It Works
This is simplified, but it captures the main idea well. A function hook in xnuspy
is a structure that resides on writeable, executable kernel memory. In most cases,
this is memory returned by `alloc_static` inside of pongoOS. It can be boiled down
to this:


```
struct {
	uint64_t replacement;
	uint32_t tramp[2];
	uint32_t orig[10];
};
```

Where `replacement` is the kernel virtual address (elaborated on later) of the
replacement function, `tramp` is a small trampoline that re-directs execution to
`replacement`, and `orig` is a larger, more complicated trampoline that represents
the original function.

One of the first things xnuspy does is determine where the EL0 replacement resides
inside the calling processes' address space. This is done so kernel functions can be
hooked from dynamic libraries. The Mach-O header which corresponds to the address of
that replacement is saved.

After, a shared user-kernel mapping of that header's `__TEXT` and `__DATA` segments
(as well as any segment in between those, if any) is created. `__TEXT` is shared so you
can call other functions from your hooks. `__DATA` is shared so changes to global
variables are seen by both EL1 and EL0.

Since this mapping is a one-to-one copy of `__TEXT` and `__DATA`, it's easy to
figure out the address of the user's replacement function on it. Given the address of
the calling processes' Mach-O header `u`, the address of the start of the
shared mapping `k`, and the address of the user's replacement function `r`, we
apply the following formula: `replacement = k + (r - u)`

After that, `replacement` is the kernel virtual address of the user's replacement
function on the shared mapping and is written to the function hook structure.
xnuspy does not re-direct execution to the EL0 address of the replacement
function because that's extremely unsafe: not only does that put us at the
mercy of the scheduler, it gives us no control over the scenario where a process
with a kernel hook dies while a kernel thread is still executing on the
replacement.

Finally, the shared mapping is marked as executable and a unconditional
immediate branch (`B`) is assembled. It directs execution to the start of `tramp`,
and is what replaces the first instruction of the now-hooked kernel function.
Unfortunately, this limits us from branching to hook structures more than 128 MB away
from a given kernel function. xnuspy does check for this scenario before booting
and falls back to unused code already in the kernelcache for the hook structures
to reside on instead if it finds that this could happen.

# Other Notes
I do my best to make sure the patchfinders work, so if something isn't working,
please open an issue.
