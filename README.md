# bolari-keyboard
Description Bolari Latin 
content = """c Bolari Latin keyboard — experimental symbol mapping
c
c Trial mapping:
c D -> x + COMBINING DIAERESIS (ẍ)
c Z -> x + COMBINING TILDE (x̃)
c C -> ā
c V -> þ
c R remains unchanged / reserved for r
c
store(&VERSION) '10.0'
store(&NAME) 'Bolari Latin Experimental'
store(&KEYBOARDVERSION) '0.1'
store(&TARGETS) 'any'

begin Unicode > use(main)

group(main) using keys
+ [K_D] > ' ̈'
+ [K_Z] > ' ̃'
+ [K_C] > 'ā'
+ [K_V] > 'þ'
"""
path = "/mnt/data/bolari_experimental.kmn"
with open(path, "w", encoding="utf-8", newline="\n") as f:
    f.write(content)
print(path)
