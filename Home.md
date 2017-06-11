**8.4 **Catching and Ignoring Signals—sigaction****
The sigaction function allows the caller to examine or specify the action associated with a
specific signal. The sig parameter of sigaction specifies the signal number for the action. The
act parameter is a pointer to a struct sigaction structure that specifies the action to be
taken. The oact parameter is a pointer to a struct sigaction structure that receives the
previous action associated with the signal. If act is NULL, the call to sigaction does not
change the action associated with the signal. If oact is NULL, the call to sigaction does not
return the previous action associated with the signal.
SYNOPSIS
#include <signal.h>
int sigaction(int sig, const struct sigaction *restrict act,
struct sigaction *restrict oact);
POSIX:CX
If successful, sigaction returns 0. If unsuccessful, sigaction returns –1 and sets errno. The
following table lists the mandatory errors for sigaction.
errno cause
EINVAL sig is an invalid signal number, or attempt to catch a signal that cannot be
caught, or attempt to ignore a signal that cannot be ignored
ENOTSUP SA_SIGINFO bit of the sa_flags is set and the implementation does not support
POSIX:RTS or POSIX:XSI
The struct sigaction structure must have at least the following members.
struct sigaction {
void (*sa_handler)(int); /* SIG_DFL, SIG_IGN or pointer to function */
sigset_t sa_mask; /* additional signals to be blocked
during execution of handler */
int sa_flags; /* special flags and options */
void(*sa_sigaction) (int, siginfo_t *, void *); /* realtime handler */
};
The storage for sa_handler and sa_sigaction may overlap, and an application should use only
one of these members to specify the action. If the SA_SIGINFO flag of the sa_flags field is
cleared, the sa_handler specifies the action to be taken for the specified signal. If the
SA_SIGINFO flag of the sa_flags field is set and the implementation supports either the POSIX:
RTS or the POSIX:XSI Extension, the sa_sigaction field specifies a signal-catching function.