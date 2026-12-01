# Buddy 2.6.2 on Galaxy A32 4G after the ptrace_stop() kernel fix

Device: Samsung SM-A325F (a32), LineageOS 23.2, kernel
`4.14.357-openela-vigus-slmkernel-aosp-a32`.

The ROM kernel had the cgroup v2 freezer backport (`6dd88130e4`) without
upstream `05b289263772`, so every ptrace stop left the tracee frozen and
`clone()` looped forever. proot hung on the first guest fork and Buddy's
install never finished.

Fix: one line in `ptrace_stop()` (`cgroup_leave_frozen(true)` after
`freezable_schedule()`), PR:
https://github.com/samsung-mt6768-aosp/android_kernel_samsung_mt6768/pull/3

After the fix, Buddy 2.6.2 completes its install (proot + Alpine + Node +
OpenCode), and chats run on OpenCode Go / `deepseek-v4.1-flash` with the
Linux tools.

- `chat-uname.png`: chat running `uname -r` through the Buddy Linux tools
- `chat-pong.png`: same model, simple reply
