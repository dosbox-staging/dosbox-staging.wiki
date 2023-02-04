# Command line interpreters

## How can i run my own command line interpreter of choice exclusively?

This is usually called running in permanent mode. The command line interpreter process fully takes over instead of being nested under DOSBox Staging COMMAND.COM.

To start off DOSBox Staging with FreeDOS FreeCOM running in permanent mode add these to your dosbox-staging.conf [autoexec] section (where FreeCOM is installed to C:\\):

```ini
C:
COMMAND.COM /P
```