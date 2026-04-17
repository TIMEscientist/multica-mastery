# Module 01 Checklist

## CLI Installation
- [ ] `multica --version` returns a version number
- [ ] I know where the binary is installed (`which multica`)

## Authentication
- [ ] I authenticated with `multica setup` or `multica login --token`
- [ ] `multica config show` displays my workspace ID

## Daemon
- [ ] `multica daemon start` succeeds
- [ ] `multica daemon status` shows "running"
- [ ] `multica runtime list` shows at least one runtime as "online"

## Runtimes
- [ ] All my agent CLIs are detected (check `runtime list`)
- [ ] If Hermes was missing, I fixed the PATH issue
- [ ] Both Claude and Hermes show "online" (if both installed)

## Complete when all boxes are checked ✓