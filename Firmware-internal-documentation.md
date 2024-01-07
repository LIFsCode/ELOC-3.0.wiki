

## Task Priorities

Task name | priority (0 lowest) | Comments
-- | -- | --
BT Task | 1 |  
PerfMonitor | 3 | should be highest available prio, to get accurate values  should be executed rarely & fast enough to avoid affecting other tasks
WaveFileWriter | 8 | should be high enough to guarantee no buffer overflows
I2SMemsSampler | 10 | should have the highest priority as long as it only retrieves data from the DMA buffer  This Task must guarantee reacting to I2S DMA transfer interrupts fast enough.  if i2s_read() is executed too slow it could cause buffer overruns, which I have currently no idea how  to detect them
app_main | 1 | The Main Task has a fixed priority of 1 higher than minimum
EI stuff | 7 | Slightly less critical than WaveFileWriter? More resource intensive