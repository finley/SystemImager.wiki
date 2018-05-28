# SystemImager v5 pre imager parameters

__Note: not all parameters are available depending on the way you specify them.
Parameters are stored in /tmp/variables.txt and are accessible to pre-install main-install and post-install scripts.

## si.debug (default: "n")
- enable/disable debug messages.
  - Shell variable: **$DEBUG**

## si.config (no default)
- maging config file. **overrides cmdline variables**
  - Shell variable: $SIS_CONFIG
