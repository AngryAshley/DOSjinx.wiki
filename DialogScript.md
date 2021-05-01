DialogScript is a simple scripting language used to create dynamic dialog including colors, wait states, character art and input.

The syntax is as follows:

- /n newline
- /h Halt, wait for key
- /s speed, 0-A A is instant
- /c color 0-F
- /w wait, time 0-9 (arbitrary amount)
- /p pitch, 0-A, A is silent
- /a load art. syntax="/aXXXX" with XXXX being the character's image's ID
- /m multiple choice menu, _ is delimiter, function returns text of chosen value
- /t free text input.
- /r exit dialog with wait for key
- /T title, _ is delimiter

Results of /m and /t force exit dialog