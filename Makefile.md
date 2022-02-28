This will prevent from creating pokeblue.gbc & it's related, it also converts "gb file" instead of "gbc file".

```diff
- roms := pokered.gbc pokeblue.gbc pokeblue_debug.gbc
+ roms := pokered.gb

...

  pokered_obj        := $(rom_obj:.o=_red.o)
- pokeblue_obj       := $(rom_obj:.o=_blue.o)
- pokeblue_debug_obj := $(rom_obj:.o=_blue_debug.o)

...

  .SUFFIXES:
  .SECONDEXPANSION:
  .PRECIOUS:
  .SECONDARY:
- .PHONY: all red blue blue_debug clean tidy compare tools
+ .PHONY: all red clean tidy compare tools

 all: $(roms)
  red:        pokered.gbc
- blue:       pokeblue.gbc
- blue_debug: pokeblue_debug.gbc

...

 tidy:
- rm -f $(roms) $(pokered_obj) $(pokeblue_obj) $(pokeblue_debug_obj) $(roms:.gbc=.map) $(roms:.gbc=.sym) rgbdscheck.o
+ rm -f $(roms) $(pokered_obj) $(roms:.gb=.map) $(roms:.gb=.sym) rgbdscheck.o
	$(MAKE) clean -C tools/

...

  $(pokered_obj):        RGBASMFLAGS += -D _RED
- $(pokeblue_obj):       RGBASMFLAGS += -D _BLUE
- $(pokeblue_debug_obj): RGBASMFLAGS += -D _BLUE -D _DEBUG

...

  $(foreach obj, $(pokered_obj), $(eval $(call DEP,$(obj),$(obj:_red.o=.asm))))
- $(foreach obj, $(pokeblue_obj), $(eval $(call DEP,$(obj),$(obj:_blue.o=.asm))))
- $(foreach obj, $(pokeblue_debug_obj), $(eval $(call DEP,$(obj),$(obj:_blue_debug.o=.asm))))

endif

...

  pokered_pad        = 0x00
- pokeblue_pad       = 0x00
- pokeblue_debug_pad = 0xff

  pokered_opt        = -jsv -n 0 -k 01 -l 0x33 -m 0x13 -r 03 -t "POKEMON RED"
- pokeblue_opt       = -jsv -n 0 -k 01 -l 0x33 -m 0x13 -r 03 -t "POKEMON BLUE"
- pokeblue_debug_opt = -jsv -n 0 -k 01 -l 0x33 -m 0x13 -r 03 -t "POKEMON BLUE"

- %.gbc: $$(%_obj) layout.link
+ %.gb: $$(%_obj) layout.link
