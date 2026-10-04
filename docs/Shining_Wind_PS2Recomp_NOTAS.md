# Shining Wind (PS2) → PS2Recomp --- Bitácora técnica

**Estado de la bitácora:** 4 de octubre de 2026\
**Juego:** Shining Wind (PS2), `SLPM_666.71`\
**Objetivo general:** obtener un port nativo mediante PS2Recomp
suficientemente funcional para arrancar el juego y, posteriormente,
permitir reemplazos externos de recursos (especialmente
`pac_townXX_XX.rax`) para facilitar la traducción JP→ES sin reconstruir
continuamente la ISO.

> Este documento está pensado como **contexto de continuidad para
> futuros chats**. Distingue hechos comprobados, cambios realizados,
> problemas resueltos y cuestiones todavía pendientes.

------------------------------------------------------------------------

## 1. Estado actual en una frase

Se consiguió **superar el primer bloqueo de arranque** causado por dos
handlers de syscall instalados dinámicamente (`0x116388` y `0x1163C0`)
que Ghidra no había identificado como funciones. Tras forzarlos como
`entry_points` en PS2Recomp, el juego avanza mucho más lejos y
actualmente queda detenido en un **nuevo bloqueo independiente**:

-   llamada indirecta `JALR`
-   origen: `0x001011F4`
-   destino: `0x003F6E00`
-   PC detenido: `0x003F6E00`
-   RA: `0x001011FC`

El próximo trabajo debe comenzar investigando ese segundo bloqueo, **sin
deshacer la solución del primero**.

------------------------------------------------------------------------

# 2. Rutas del entorno

## ELF del juego

``` text
D:\NO_LABEL\SLPM_666.71
```

## Repositorio PS2Recomp

``` text
D:\PS2Recomp
```

## Ejecutable del recompiler

``` text
D:\PS2Recomp\out\build\ps2xRecomp\ps2_recomp.exe
```

## Runtime

``` text
D:\PS2Recomp\ps2xRuntime
```

## Output generado por PS2Recomp

``` text
D:\PS2Recomp\output
```

## Código generado copiado al runner

``` text
D:\PS2Recomp\ps2xRuntime\src\runner
```

## Headers del runtime

``` text
D:\PS2Recomp\ps2xRuntime\include
```

## Build del runtime

``` text
D:\PS2Recomp\out\runtime-build
```

## Ejecutable resultante

``` text
D:\PS2Recomp\out\runtime-build\Release\ps2EntryRunner.exe
```

## CMake

``` text
D:\dev\cmake-4.4.3-windows-x86_64\bin\cmake.exe
```

## CSV exportado desde Ghidra

``` text
D:\PS2Recomp\shining_wind_ghidra.csv
```

## Configuración principal actual

``` text
D:\PS2Recomp\shining_wind_ghidra.toml
```

También existe:

``` text
D:\PS2Recomp\shining_wind_analyzer.toml
```

pero el trabajo descrito en esta bitácora se hizo con
`shining_wind_ghidra.toml`.

## Script de Ghidra

``` text
C:\Users\pablo\ghidra_scripts\ExportPS2Functions.java
```

------------------------------------------------------------------------

# 3. Comandos principales conocidos

## Recompilar/regenerar C++ desde el ELF + CSV de Ghidra

``` bat
D:\PS2Recomp\out\build\ps2xRecomp\ps2_recomp.exe D:\PS2Recomp\shining_wind_ghidra.toml
```

## Copiar output generado al runner

``` bat
xcopy D:\PS2Recomp\output\* D:\PS2Recomp\ps2xRuntime\src\runner\ /E /Y
```

En la recompilación que resolvió el primer bloqueo se copiaron
aproximadamente:

``` text
9645 archivo(s)
```

## Compilar runtime

``` bat
D:\dev\cmake-4.4.3-windows-x86_64\bin\cmake.exe --build D:\PS2Recomp\out\runtime-build --config Release
```

## Ejecutar Shining Wind

``` bat
D:\PS2Recomp\out\runtime-build\Release\ps2EntryRunner.exe "D:\NO_LABEL\SLPM_666.71"
```

## Buscar direcciones en los `.cpp` generados

Ejemplo:

``` bat
findstr /S /N /I /C:"1163c0" /C:"116388" D:\PS2Recomp\output\*.cpp
```

------------------------------------------------------------------------

# 4. Exportación desde Ghidra: problema anterior ya corregido

El exportador original de funciones de Ghidra tenía un problema
importante: calculaba el final de una función usando el **máximo address
de todo el body**.

En Ghidra algunas funciones poseen bodies discontinuos. Eso producía
rangos artificialmente enormes, haciendo que el CSV describiera
funciones que aparentemente cubrían grandes regiones que en realidad no
pertenecían de forma continua a la función.

## Corrección aplicada

El script `ExportPS2Functions.java` fue modificado para tomar únicamente
el **AddressRange que contiene el entry point de la función**.

Esto eliminó los rangos falsos.

## Verificación

El CSV corregido terminó con:

``` text
0 mismatches de (End - Start) != Size
```

Ejemplos de funciones corregidas:

``` text
FUN_00167b98,0x00167B98,0x00167BC4,44
FUN_00167d88,0x00167D88,0x00167DCC,68
```

## Resultado de recompilación de esa etapa

Se obtuvo aproximadamente:

``` text
9640 funciones
9586 recompiladas
54 stubs
0 decode failures
0 errors
```

Por tanto, **no volver al comportamiento anterior del exportador de
Ghidra**.

------------------------------------------------------------------------

# 5. Configuración actual de `shining_wind_ghidra.toml`

La parte relevante comienza así:

``` toml
[general]
input = "D:\\NO_LABEL\\SLPM_666.71"
output = "D:\\PS2Recomp\\output"
ghidra_output = "D:\\PS2Recomp\\shining_wind_ghidra.csv"
single_file_output = false
patch_syscalls = false
patch_cop0 = true
patch_cache = true
```

Se agregaron los siguientes `entry_points` para solucionar el primer
bloqueo:

``` toml
entry_points = [
  "0x00116388",
  "0x001163C0",
]
```

Por tanto actualmente debe verse aproximadamente:

``` toml
patch_syscalls = false
patch_cop0 = true
patch_cache = true
entry_points = [
  "0x00116388",
  "0x001163C0",
]
stubs = [
```

**No eliminar estos entrypoints.**

El TOML contiene además 54 stubs conocidos del runtime, entre ellos
llamadas como `SetGsCrt`, `AddIntcHandler`, `CreateThread`,
`FlushCache`, etc.

------------------------------------------------------------------------

# 6. Primer bloqueo de arranque --- RESUELTO

## Síntoma original

El ELF cargaba correctamente:

``` text
code segment: 0x100000 - 0x452200
filesz: 0x31e380
memsz: 0x352200
entry point: 0x100008
```

También aparecía:

``` text
[SetupHeap] base=0x45c980 ...
```

Pero después el juego quedaba atrapado alrededor de:

``` text
PC ≈ 0x1164D0
```

y en algunas observaciones:

``` text
0x1164E4
```

con:

``` text
RA=0x1164E4
activeThreads=1
```

sin actividad útil de:

``` text
DMA
GIF
GS
VIF
```

------------------------------------------------------------------------

# 7. Investigación del primer bloqueo

Se estudió la función:

``` text
FUN_00116448
```

que repetidamente llama a:

``` text
FUN_00116400
```

El comportamiento parecía inicialmente relacionado con el syscall
`0x83`, conocido por el runtime como `FindAddress`.

La rutina `FUN_00116400` tiene esencialmente:

``` asm
addiu v1, zero, 0x83
syscall 0
jr ra
```

El C++ generado correspondiente era válido y ejecutaba:

``` cpp
runtime->handleSyscall(rdram, ctx, 0x0u);
```

------------------------------------------------------------------------

# 8. Instrumentación agregada durante la investigación

Estas modificaciones fueron de diagnóstico. Algunas pueden seguir
presentes actualmente.

## 8.1 `FindAddress`

Archivo:

``` text
D:\PS2Recomp\ps2xRuntime\src\lib\Kernel\Syscalls\System.cpp
```

Se agregó al comienzo de `FindAddress(...)`:

``` cpp
std::cerr << "[TEST] FindAddress CALLED"
          << " pc=0x" << std::hex << ctx->pc
          << " a0=0x" << getRegU32(ctx, 4)
          << " a1=0x" << getRegU32(ctx, 5)
          << " a2=0x" << getRegU32(ctx, 6)
          << std::dec << std::endl;
```

Hallazgo importante:

**Este mensaje nunca aparecía.**

Eso demostró que el syscall `0x83` no estaba llegando al `FindAddress`
nativo del runtime.

------------------------------------------------------------------------

## 8.2 Scheduler

En `EeScheduler.cpp`, antes del lookup, se agregó:

``` cpp
if (context.pc == 0x116400u)
{
    std::cerr << "[TEST] SCHEDULER reached PC=0x116400" << std::endl;
}
```

Este mensaje sí aparecía repetidamente.

------------------------------------------------------------------------

## 8.3 Función generada `FUN_00116400`

Archivo generado:

``` text
FUN_00116400_0x116400.cpp
```

Se agregó `<iostream>` y:

``` cpp
std::cerr << "[TEST] ENTER FUN_00116400 pc=0x"
          << std::hex << ctx->pc
          << std::dec << std::endl;
```

También, inmediatamente antes del syscall:

``` cpp
std::cerr << "[TEST] BEFORE SYSCALL"
          << " pc=0x" << std::hex << ctx->pc
          << " v1=0x" << GPR_U32(ctx, 3)
          << std::dec << std::endl;
```

La salida confirmó:

``` text
pc=0x116408
v1=0x83
```

Es decir, el código recompilado estaba efectivamente intentando ejecutar
syscall `0x83`.

------------------------------------------------------------------------

## 8.4 `handleSyscall`

En `ps2_runtime.cpp`, en el segundo `handleSyscall`, después de
determinar `syscallId`, se agregó:

``` cpp
if (syscallId == 0x83u)
{
    std::cerr << "[TEST] handleSyscall GOT 0x83" << std::endl;
}
```

También aparecía repetidamente.

Esto confirmó la cadena:

``` text
Scheduler
→ FUN_00116400
→ syscall
→ handleSyscall(0x83)
```

El problema debía estar después.

------------------------------------------------------------------------

# 9. Descubrimiento decisivo: syscall overrides

En `Dispatcher.cpp`, `dispatchNumericSyscall()` comienza aproximadamente
así:

``` cpp
bool dispatchNumericSyscall(uint32_t syscallNumber,
                            uint8_t *rdram,
                            R5900Context *ctx,
                            PS2Runtime *runtime)
{
    if (dispatchSyscallOverride(syscallNumber, rdram, ctx, runtime))
    {
        return true;
    }

    switch (syscallNumber)
    {
        ...
        case 0x83:
            FindAddress(rdram, ctx, runtime);
            return true;
```

Por tanto, antes de ejecutar el `FindAddress` normal, el runtime
pregunta si el juego instaló un **override de ese syscall**.

Esto explicaba por qué `FindAddress()` nunca era alcanzado.

------------------------------------------------------------------------

# 10. `SetSyscall` y handlers instalados por Shining Wind

En `System.cpp`:

``` cpp
void SetSyscall(uint8_t *rdram, R5900Context *ctx, PS2Runtime *runtime)
{
    const uint32_t syscallIndex = getRegU32(ctx, 4);
    const uint32_t handler = getRegU32(ctx, 5);
    runtime->setEeSyscallOverride(rdram, syscallIndex, handler);
    setReturnS32(ctx, 0);
}
```

Se agregó:

``` cpp
std::cerr << "[TEST] SetSyscall"
          << " index=0x" << std::hex << syscallIndex
          << " handler=0x" << handler
          << std::dec << std::endl;
```

La salida confirmó al inicio:

``` text
[TEST] SetSyscall index=0x83 handler=0x1163c0
[TEST] SetSyscall index=0x5a handler=0x116388
```

Por tanto Shining Wind **intencionalmente reemplaza syscalls del kernel
con código propio**.

En particular:

``` text
syscall 0x83 → 0x001163C0
syscall 0x5A → 0x00116388
```

------------------------------------------------------------------------

# 11. `dispatchSyscallOverride`

La función investigada era aproximadamente:

``` cpp
bool dispatchSyscallOverride(uint32_t syscallNumber,
                             uint8_t *rdram,
                             R5900Context *ctx,
                             PS2Runtime *runtime)
{
    uint32_t handler = 0u;

    if (!runtime || !ctx ||
        !runtime->findEeSyscallOverride(syscallNumber, handler) ||
        handler == 0u)
    {
        return false;
    }

    EeScheduler &scheduler = runtime->eeScheduler();
    scheduler.bindMainContextForSyscall(*ctx, rdram);

    if (scheduler.hasInvocation(
            GuestInvocationKind::SyscallOverride,
            syscallNumber))
    {
        return false;
    }

    if (!runtime->hasFunction(handler))
    {
        setReturnS32(ctx, KE_ERROR);
        return true;
    }

    GuestInvocation invocation{};
    invocation.kind = GuestInvocationKind::SyscallOverride;
    invocation.tag = syscallNumber;
    invocation.context = *ctx;
    invocation.context.pc = handler;

    SET_GPR_U32(&invocation.context, 29,
                scheduler.invocationStackTop());
    SET_GPR_U32(&invocation.context, 31, 0u);

    invocation.onComplete =
        [](const R5900Context &completed,
           R5900Context &parent)
    {
        parent.r[2] = completed.r[2];
    };

    scheduler.invokeCurrent(std::move(invocation));
}
```

## Bug adicional observado

La función devuelve `bool`, pero después de:

``` cpp
scheduler.invokeCurrent(std::move(invocation));
```

no se veía un:

``` cpp
return true;
```

Esto constituye potencial comportamiento indefinido y **debe
revisarse/corregirse posteriormente**.

Sin embargo, **NO era la causa inmediata del primer loop**, porque el
flujo se detenía antes en:

``` cpp
if (!runtime->hasFunction(handler))
```

------------------------------------------------------------------------

# 12. Confirmación exacta de la causa del primer bloqueo

Se instrumentó `dispatchSyscallOverride` para `0x83`:

``` cpp
if (syscallNumber == 0x83u)
{
    uint32_t testHandler = 0u;
    const bool found =
        runtime &&
        runtime->findEeSyscallOverride(
            syscallNumber, testHandler);

    std::cerr << "[TEST] OVERRIDE 0x83"
              << " found=" << found
              << " handler=0x"
              << std::hex << testHandler
              << std::dec << std::endl;
}
```

También dentro de:

``` cpp
if (!runtime->hasFunction(handler))
```

se agregó:

``` cpp
std::cerr << "[TEST] OVERRIDE HANDLER MISSING"
          << " syscall=0x" << std::hex << syscallNumber
          << " handler=0x" << handler
          << std::dec << std::endl;
```

La salida original era:

``` text
[TEST] BEFORE SYSCALL pc=0x116408 v1=0x83
[TEST] handleSyscall GOT 0x83
[TEST] OVERRIDE 0x83 found=1 handler=0x1163c0
[TEST] OVERRIDE HANDLER MISSING syscall=0x83 handler=0x1163c0
```

## Causa raíz confirmada

La secuencia era:

``` text
Shining Wind ejecuta SetSyscall
↓
instala 0x1163C0 como handler de syscall 0x83
↓
más tarde ejecuta syscall 0x83
↓
dispatchSyscallOverride intercepta correctamente
↓
runtime->hasFunction(0x1163C0) == false
↓
runtime devuelve KE_ERROR
↓
el código del juego vuelve a intentar
↓
loop infinito
```

Por tanto, **NO correspondía forzar el `FindAddress` nativo**. El juego
había reemplazado deliberadamente ese syscall y había que ejecutar su
handler.

------------------------------------------------------------------------

# 13. Por qué `0x116388` y `0x1163C0` no existían

El CSV de Ghidra alrededor de esa región contenía:

``` text
FUN_001162f0,0x001162F0,0x00116308,24
FUN_00116308,0x00116308,0x00116368,96
FUN_00116378,0x00116378,0x00116388,16
```

No había funciones comenzando en:

``` text
0x00116388
0x001163C0
```

Sin embargo, el juego las utilizaba dinámicamente como handlers.

Antes de la solución, `register_functions.cpp` tenía entradas como:

``` text
FUN_00116308 ... 0x116308
FUN_00116308 ... 0x116344
FUN_00116308 ... 0x116354
FUN_00116378 ... 0x116378
FUN_00116378 ... 0x116380
```

pero ninguna para:

``` text
0x116388
0x1163C0
```

------------------------------------------------------------------------

# 14. Descubrimiento de `entry_points` en PS2Recomp

Se buscó en el código fuente:

``` bat
findstr /S /N /I /C:"additional_entry" /C:"entrypoint" D:\PS2Recomp\ps2xRecomp\*.cpp D:\PS2Recomp\ps2xRecomp\*.h
```

Entre los resultados importantes:

``` text
config_manager.cpp:
appendEntryPointHints(general, "entry_points");
appendEntryPointHints(data, "entry_points");
```

También:

``` text
ps2_recompiler.cpp:
discoverAdditionalEntryPoints()
```

y el reporter incluye:

``` text
Additional entrypoints
```

Esto confirmó que PS2Recomp posee soporte explícito para **entrypoints
adicionales/forzados**.

------------------------------------------------------------------------

# 15. Solución aplicada al primer bloqueo

Se agregó al `[general]` de:

``` text
D:\PS2Recomp\shining_wind_ghidra.toml
```

lo siguiente:

``` toml
entry_points = [
  "0x00116388",
  "0x001163C0",
]
```

Luego se ejecutó nuevamente:

``` bat
D:\PS2Recomp\out\build\ps2xRecomp\ps2_recomp.exe D:\PS2Recomp\shining_wind_ghidra.toml
```

La recompilación terminó con:

``` text
Recompilation completed successfully
```

Aparecieron numerosas advertencias:

``` text
unresolved JR/JALR ... promoted N fallback entries
```

Estas advertencias **no fueron el problema que estábamos solucionando**
y por ahora se dejaron aparte.

------------------------------------------------------------------------

# 16. Verificación de los nuevos entrypoints

Se ejecutó:

``` bat
findstr /S /N /I /C:"1163c0" /C:"116388" D:\PS2Recomp\output\*.cpp
```

PS2Recomp generó:

``` text
D:\PS2Recomp\output\entry_116388_0x1163c0.cpp
```

con:

``` text
Function: entry_116388
Address: 0x116388 - 0x1163c0
```

y:

``` text
D:\PS2Recomp\output\entry_1163c0_0x116400.cpp
```

con:

``` text
Function: entry_1163c0
Address: 0x1163c0 - 0x116400
```

Además, `register_functions.cpp` pasó a contener:

``` cpp
g_ps2RecompiledFunctionTable[22752] =
    entry_116388_0x1163c0; // 0x116388

g_ps2RecompiledFunctionTable[22766] =
    entry_1163c0_0x116400; // 0x1163c0
```

Esto confirmó que ambos handlers quedaron realmente disponibles para
`runtime->hasFunction()`.

------------------------------------------------------------------------

# 17. Resultado después de recompilar el runtime

Se copiaron los nuevos archivos al runner:

``` bat
xcopy D:\PS2Recomp\output\* D:\PS2Recomp\ps2xRuntime\src\runner\ /E /Y
```

y se compiló:

``` bat
D:\dev\cmake-4.4.3-windows-x86_64\bin\cmake.exe --build D:\PS2Recomp\out\runtime-build --config Release
```

La compilación produjo los warnings conocidos:

``` text
LNK4006: CloseWindow ya se definió...
LNK4006: ShowCursor ya se definió...
LNK4088: la imagen se está generando debido a /FORCE...
```

pero produjo correctamente:

``` text
D:\PS2Recomp\out\runtime-build\Release\ps2EntryRunner.exe
```

Estos warnings de linking son conocidos y **no impidieron ejecutar el
runner**.

------------------------------------------------------------------------

# 18. PRIMER BLOQUEO SUPERADO --- evidencia

Al ejecutar:

``` bat
D:\PS2Recomp\out\runtime-build\Release\ps2EntryRunner.exe "D:\NO_LABEL\SLPM_666.71"
```

se observó:

``` text
[TEST] SetSyscall index=0x83 handler=0x1163c0
[TEST] SetSyscall index=0x5a handler=0x116388

[TEST] handleSyscall GOT 0x83
[TEST] OVERRIDE 0x83 found=1 handler=0x1163c0

[TEST] handleSyscall GOT 0x83
[TEST] OVERRIDE 0x83 found=1 handler=0x1163c0
```

Crucialmente, **ya no apareció**:

``` text
[TEST] OVERRIDE HANDLER MISSING syscall=0x83 handler=0x1163c0
```

y el programa siguió ejecutando muchas otras direcciones.

Por tanto:

> **El bloqueo original alrededor de `0x1164D0` causado por el handler
> faltante de syscall `0x83` está resuelto.**

------------------------------------------------------------------------

# 19. Otros syscall overrides observados después de superar el primer bloqueo

Una vez que el juego avanzó, aparecieron más instalaciones dinámicas:

``` text
SetSyscall index=0x5a handler=0x1169f0
```

seguido de:

``` text
OVERRIDE HANDLER MISSING syscall=0x5a handler=0x1169f0
```

También:

``` text
SetSyscall index=0x5b handler=0x80076000
OVERRIDE HANDLER MISSING syscall=0x5b handler=0x80076000
```

Posteriormente:

``` text
SetSyscall index=0xfc handler=0xffffffff
SetSyscall index=0xfe handler=0xffffffff
SetSyscall index=0xfd handler=0xffffffff
SetSyscall index=0xff handler=0xffffffff
SetSyscall index=0x12c handler=0xffffffff
SetSyscall index=0x8 handler=0xffffffff
```

Más tarde:

``` text
SetSyscall index=0x5a handler=0x115b18
OVERRIDE HANDLER MISSING syscall=0x5a handler=0x115b18
```

y:

``` text
SetSyscall index=0x5b handler=0x80075000
SetSyscall index=0x54 handler=0x116080
```

seguido de varias instalaciones a `0xffffffff`:

``` text
0x55
0x56
0x57
0x58
0x59
```

## Advertencia

No agregar automáticamente todos estos valores como `entry_points`.

Especialmente:

``` text
0x80075000
0x80076000
0xFFFFFFFF
```

pertenecen potencialmente a categorías distintas (direcciones
kernel/alta memoria, sentinelas, etc.) y requieren análisis específico.

Los handlers dentro del ELF, como:

``` text
0x1169F0
0x115B18
0x116080
```

sí son candidatos a investigación, pero todavía **no se ha demostrado
que agregar cada uno como entrypoint sea la solución correcta**.

------------------------------------------------------------------------

# 20. Segundo bloqueo actual

Después de superar el problema de `0x1163C0`, la ejecución avanzó hasta:

``` text
[guest-branch:missing-target]
kind=IndirectCall
op=JALR
source=0x1011f4
target=0x3f6e00
pc=0x3f6e00
ra=0x1011fc
```

Otros registros del diagnóstico:

``` text
sp=0x1efff90
gp=0x425f70

a0=0x3fed80
a1=0x3fef58
a2=0x41df30
a3=0x41df30

s0=0x3fed80
s1=0x41df30

v0=0x3f6e00
v1=0x426888
```

El diagnóstico indicó:

``` text
a0Readable=yes
a0[0]=0x3f6e00
a0[4]=0x3f6e20
a0[8]=0x3f6ed0
a0[c]=0x3f6ee0
```

y lo mismo para `s0`.

También:

``` text
recordReadable=yes
record[0]=0x27bdffd0
record[4]=0x3c040044
record[8]=0xffbf0000
record[c]=0xc067cd8
```

y:

``` text
vtableReadable=yes
vtbl[0]=0x44806000
vtbl[4]=0x3c040044
vtbl[8]=0x2484e6a0
vtbl[c]=0x46006346
```

El runtime indicó:

``` text
codeRegion=yes
policy=1
```

------------------------------------------------------------------------

# 21. Trace previo al segundo bloqueo

El trace reportado antes del `JALR` faltante fue:

``` text
0x1169d0
→ 0x1169e0
→ 0x1169e0
→ 0x10c460
→ 0x10c460
→ 0x1169d0
→ 0x116a28
→ 0x1169d0
→ 0x116a28
→ ...
→ 0x116bb0
→ 0x194938
→ 0x117e80
→ 0x10bed0
→ 0x1162a0
→ 0x116b80
→ 0x116ba0
→ 0x116b90
→ 0x10cd28
→ 0x10bf20
→ 0x1162f0
→ 0x116df0
→ 0x1162a0
→ 0x1162f0
→ 0x10cfb8
→ 0x10c1e0
→ 0x10bfe0
→ 0x10c1f0
→ 0x116680
→ 0x116618
→ 0x10c290
→ 0x10c280
→ 0x10c290
→ 0x10c280
→ 0x115b70
→ 0x115b60
→ 0x115b08
→ 0x10c460
→ 0x10c460
→ 0x115b60
→ ...
→ 0x1001f0
→ 0x10c460
→ 0x1a58f0
→ 0x100420
```

Finalmente:

``` text
source=0x1011f4
target=0x3f6e00
```

------------------------------------------------------------------------

# 22. Estado estable después del segundo bloqueo

Los ticks posteriores quedaron en:

``` text
tick=120 pc=0x3f6e00 ra=0x1011fc
tick=240 pc=0x3f6e00 ra=0x1011fc
tick=360 pc=0x3f6e00 ra=0x1011fc
tick=480 pc=0x3f6e00 ra=0x1011fc
```

con:

``` text
activeThreads=1
dma=0
gif=0
gsw=0
vif=0
```

Al cerrar manualmente la ventana:

``` text
Game thread returned. PC=0x3f6e00 RA=0x1011fc
```

Por tanto el **bloqueo actual reproducible** es `0x003F6E00`.

------------------------------------------------------------------------

# 23. Próxima investigación recomendada

El siguiente paso lógico es determinar por qué:

``` text
JALR @ 0x001011F4
```

intenta saltar a:

``` text
0x003F6E00
```

y por qué esa dirección no tiene un target recompilado registrado.

Antes de modificar nada, conviene responder:

1.  ¿`0x3F6E00` pertenece a una función conocida en
    `shining_wind_ghidra.csv`?
2.  ¿Aparece como comienzo, interior o final de alguna función?
3.  ¿Existe código generado que cubra `0x3F6E00`?
4.  ¿Está presente en `register_functions.cpp`?
5.  ¿El JALR de `0x1011F4` proviene de una tabla de funciones/vtable?
6.  ¿`0x3F6E00` es realmente código estático del ELF o código/estructura
    copiada/relocalizada durante el arranque?
7.  ¿Agregar `0x3F6E00` como `entry_point` sería correcto, o solamente
    ocultaría un problema de análisis/registro?

Dado que el diagnóstico muestra:

``` text
v0=0x3f6e00
a0[0]=0x3f6e00
```

hay indicios de que la dirección proviene de una estructura/tabla
utilizada por una llamada indirecta, pero esto todavía debe verificarse.

**No agregar `0x3F6E00` a ciegas hasta inspeccionar CSV, ELF y código
generado.**

------------------------------------------------------------------------

# 24. Comandos útiles para comenzar el segundo bloqueo

En un nuevo chat, una buena primera prueba sería buscar la dirección en
el CSV:

``` bat
findstr /I /C:"003F6E" /C:"0x3F6E" D:\PS2Recomp\shining_wind_ghidra.csv
```

y después en el código generado:

``` bat
findstr /S /N /I /C:"3f6e00" D:\PS2Recomp\output\*.cpp
```

También conviene inspeccionar el código generado que contiene:

``` text
0x1011F4
```

para entender de dónde sale el registro utilizado por el `JALR`.

------------------------------------------------------------------------

# 25. Warnings `unresolved JR/JALR`

Al regenerar con los entrypoints adicionales aparecieron muchísimas
advertencias como:

``` text
[warning] control-flow function=FUN_xxxxxxxx addr=0x........
- unresolved JR/JALR at ...
- promoted N fallback entries
```

Ejemplos vistos:

``` text
FUN_0036b0c0
FUN_0036b200
FUN_0036b270
...
FUN_003759c0
FUN_00375b40
FUN_00379460
FUN_00379530
```

Esto indica que el analizador de control de flujo está promoviendo
destinos fallback ante saltos indirectos que no puede resolver
estáticamente.

**No se ha determinado todavía si estos warnings son normales/esperables
para este juego o si algunos explicarán bloqueos posteriores.**

No confundirlos con el primer problema ya resuelto de syscall override.

------------------------------------------------------------------------

# 26. Bug pendiente del runtime: retorno de `dispatchSyscallOverride`

Revisar más adelante este fragmento:

``` cpp
scheduler.invokeCurrent(std::move(invocation));
```

La función:

``` cpp
bool dispatchSyscallOverride(...)
```

aparentemente termina después de esa llamada sin:

``` cpp
return true;
```

Si el código fuente sigue exactamente así, debería corregirse
probablemente a:

``` cpp
scheduler.invokeCurrent(std::move(invocation));
return true;
```

pero conviene verificar primero el código actual y la semántica esperada
antes de fijarlo definitivamente.

Este bug **no era la causa del primer bloqueo**, pero puede generar
comportamiento indefinido una vez que un override válido sí logra
ejecutarse.

------------------------------------------------------------------------

# 27. Objetivo futuro: reemplazo externo de recursos

Una vez que el port pueda avanzar suficientemente y llegue al filesystem
del juego, el objetivo principal del proyecto de traducción es
interceptar la carga de recursos.

Existe un archivo de override personalizado:

``` text
D:\PS2Recomp\ps2xRuntime\src\lib\shining_wind_overrides.cpp
```

con registro del juego aproximadamente:

``` cpp
PS2_REGISTER_GAME_OVERRIDE(
    "Shining Wind",
    "SLPM_666.71",
    0u,
    0u,
    applyShiningWind);
```

El objetivo es permitir algo conceptualmente así:

``` text
Juego solicita pac_townXX_XX.rax
          |
          v
¿Existe archivo externo modificado?
     /              \
   sí                no
   |                  |
cargar externo     cargar original
```

La intención es **preservar el allocator del propio juego** y conservar
el sistema VOL/ROFS original como fallback.

------------------------------------------------------------------------

# 28. Direcciones futuras relacionadas con filesystem

Se habían identificado como zonas especialmente interesantes:

``` text
0x0012A940
0x0012B4C8
```

La idea futura era:

-   estudiar/mapping alrededor de `0x0012A940`;
-   realizar el hook aproximadamente en `0x0012B4C8`;
-   hacerlo **después de que el juego realice su asignación natural de
    memoria**, para no romper su allocator;
-   si existe reemplazo externo, cargarlo;
-   de lo contrario continuar con el comportamiento original VOL/ROFS.

Esto todavía **NO es el bloqueo actual**.

Primero hay que conseguir que el juego avance por la inicialización.

------------------------------------------------------------------------

# 29. Proyecto de traducción al que servirá el port

El objetivo final es traducir **Shining Wind JP → ES**.

Recursos ya investigados en trabajos anteriores incluyen:

``` text
PAC_TOWN
DPKs de UI
TDMV
TITLE.RAX
```

`TITLE.RAX` contiene material relacionado con la intro/TDMV.

También se han estudiado formatos gráficos/raw como:

``` text
NOW LOADING: 80×16
bg_sb09.raw: 320×128
retratos: 110×110
cursores: 80×7
Menu_crystal_c.raw: 64×48
```

En trabajo previo de texto:

``` text
extracción ≈ 56 MB
```

y se observó, entre otras cosas, un patrón de puntero:

``` text
c0 fd 3f
```

En PCSX2 se había identificado:

``` text
0x00447D6C
```

como puntero relacionado con strings.

Estos datos pertenecen al proyecto de traducción y serán útiles cuando
el port alcance correctamente la carga de recursos.

------------------------------------------------------------------------

# 30. Qué NO hacer al retomar el proyecto

Para evitar repetir errores o perder avances:

-   No volver al exportador antiguo de Ghidra que usaba el máximo
    address de bodies discontinuos.
-   No eliminar `0x00116388` y `0x001163C0` de `entry_points`.
-   No reemplazar el syscall `0x83` directamente por el `FindAddress`
    nativo: Shining Wind instala intencionalmente su propio handler.
-   No agregar indiscriminadamente todos los `OVERRIDE HANDLER MISSING`
    como entrypoints.
-   No tratar `0x80075000`, `0x80076000` o `0xFFFFFFFF` como funciones
    normales del ELF sin investigar su significado.
-   No asumir que los numerosos warnings `unresolved JR/JALR` son todos
    errores fatales.
-   No empezar todavía por los hooks de `pac_town`; el juego aún está en
    fase de conseguir un arranque funcional.
-   No asumir que `0x3F6E00` debe simplemente agregarse como entrypoint:
    primero inspeccionarlo.

------------------------------------------------------------------------

# 31. Hitos del proyecto

## Hito 1 --- Exportación coherente de funciones desde Ghidra

**COMPLETADO**

Se corrigieron los rangos discontinuos y el CSV quedó consistente.

## Hito 2 --- Recompilación masiva del ELF

**COMPLETADO**

Aproximadamente 9.6k funciones recompiladas y sin decode failures.

## Hito 3 --- Diagnosticar loop inicial `0x1164D0`

**COMPLETADO**

Causa encontrada: syscall override válido apuntaba a función no
recompilada.

## Hito 4 --- Recompilar handlers `0x116388` y `0x1163C0`

**COMPLETADO**

Se resolvió mediante `entry_points`.

## Hito 5 --- Superar primer bloqueo

**COMPLETADO --- 4 de octubre de 2026**

La ejecución avanza más allá del antiguo loop.

## Hito 6 --- Resolver `JALR 0x1011F4 → 0x3F6E00`

**ACTUAL / PENDIENTE**

Este es el punto exacto donde debe retomarse el debugging.

## Hito 7 --- Llegar a inicialización gráfica/filesystem estable

**PENDIENTE**

## Hito 8 --- Llegar al título/menú o gameplay

**PENDIENTE**

## Hito 9 --- Hook de recursos externos

**PENDIENTE**

## Hito 10 --- Flujo práctico de traducción JP→ES sin reconstrucción continua de ISO

**OBJETIVO FINAL**

------------------------------------------------------------------------

# 32. Resumen mínimo para otro ChatGPT

Si no hay tiempo de leer todo el documento, usar este contexto:

> Estamos porteando Shining Wind PS2 (`SLPM_666.71`) con PS2Recomp. El
> CSV viene de Ghidra y el exporter ya fue corregido para no generar
> rangos gigantes por function bodies discontinuos. El primer boot se
> colgaba en `0x1164D0`. Descubrimos que el juego hace
> `SetSyscall(0x83, 0x1163C0)` y `SetSyscall(0x5A, 0x116388)`.
> `dispatchSyscallOverride()` interceptaba `0x83`, pero
> `runtime->hasFunction(0x1163C0)` era false porque Ghidra no había
> creado funciones en `0x116388/0x1163C0`. Se agregaron al `[general]`
> del `shining_wind_ghidra.toml`:
>
> ``` toml
> entry_points = [
>   "0x00116388",
>   "0x001163C0",
> ]
> ```
>
> PS2Recomp generó `entry_116388_0x1163c0.cpp` y
> `entry_1163c0_0x116400.cpp` y los registró. Después de
> regenerar/copiar/recompilar, el loop original desapareció. El nuevo
> bloqueo es
> `[guest-branch:missing-target] kind=IndirectCall op=JALR source=0x1011f4 target=0x3f6e00`,
> quedando `PC=0x3F6E00`, `RA=0x1011FC`. Hay además overrides faltantes
> como `0x1169F0`, `0x115B18` y direcciones kernel
> `0x80075000/0x80076000`, pero todavía no se debe asumir que son el
> bloqueo principal. El siguiente paso es investigar `0x3F6E00` en
> CSV/output/register_functions y el código alrededor de `0x1011F4`. Más
> adelante queremos hookear carga de `pac_townXX_XX.rax`, probablemente
> alrededor de `0x12A940/0x12B4C8`, preservando allocator y fallback
> VOL/ROFS.

------------------------------------------------------------------------

# 33. Estado exacto al cerrar esta bitácora

**Último resultado conocido:**

``` text
[guest-branch:missing-target]
kind=IndirectCall
op=JALR
source=0x1011f4
target=0x3f6e00
pc=0x3f6e00
ra=0x1011fc
```

Ticks:

``` text
tick=120 pc=0x3f6e00 ra=0x1011fc
tick=240 pc=0x3f6e00 ra=0x1011fc
tick=360 pc=0x3f6e00 ra=0x1011fc
tick=480 pc=0x3f6e00 ra=0x1011fc
```

**Conclusión:** el primer bloqueo está resuelto. La próxima sesión debe
comenzar con el análisis del target indirecto `0x003F6E00`.

------------------------------------------------------------------------

## Fin de la bitácora --- revisión 1
