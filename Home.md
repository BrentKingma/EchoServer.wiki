# Echo Server and Client Notes:

Learned about the [select function](https://docs.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-select), having the ability to control your blocking calls, such as (send, recv, accept). Adding a delay between each check using [TIMEVAL](https://docs.microsoft.com/en-us/windows/win32/api/winsock/ns-winsock-timeval).

The only part I dont understand quite yet is the FD_SETS before the select call. I had a similar [issue](https://gamedev.net/forums/topic/369774-winsock-select-errno-10022/3436761/) and the answer to that was to recall the FD functions every time before select call.

