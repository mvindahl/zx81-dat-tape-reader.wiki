## Editor format:
Each line represents a burst of 3.2KHz pulses. There are three recognized formats:

- [bit value] [offset]:[length]
- [bit value] [offset]
- [bit value]

Also, the hash character ('#') may be used for commenting out the rest of a line.

Lines which do not conform to the format, such as blank lines, are disregarded

## Elements
- bit value is a single character. Any may work, but '0' and '1' have special significance.
- offset is specified in number of samples. If omitted, the burst will be rendered at the expected distance from the previous burst.
- length is also specified in number of samples. If omitted, the renderer will attempt to render the length correctly for bit values '0' or '1'

## Exporting
When data is exported, only the bit value is considered, and any bit values apart from '0' and '1' are disregarded.