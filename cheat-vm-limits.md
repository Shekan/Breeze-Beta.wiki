# These are the defined sizes
  constexpr static size_t MaximumProgramOpcodeCount = 0x400;
  constexpr static size_t NumRegisters = 0x10;
  constexpr static size_t NumReadableStaticRegisters = 0x80;
  constexpr static size_t NumWritableStaticRegisters = 0x80;
  constexpr static size_t NumStaticRegisters = NumReadableStaticRegisters + NumWritableStaticRegisters;

# Each cheat has this data structure
        char readable_name[0x40]; The cheat label is limited to 64 characters, you can have more in the file but only the first 40 will be recognised
        uint32_t num_opcodes; 
        uint32_t opcodes[0x100]; You can only have 256 opcodes in each cheat


