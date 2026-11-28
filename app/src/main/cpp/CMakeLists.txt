# =============================================================================
# CMakeLists.txt — biblioteca nativa do app Android (libbiblia1911.so)
#
# O que faz: compila a ponte JNI (native-lib.cpp) junto com o kernel da Bíblia.
# Por quê:   desde 28/11/2026 o texto vem do kernel (pasta kernel/), o mesmo
#            resultado do motor.biblia.c, cerca de 12 vezes mais rápido.
# Fonte:     kernel/LEIAME.md
# =============================================================================
cmake_minimum_required(VERSION 3.22.1)

project("biblia1911")

add_compile_definitions(__ANDROID_APP__)

# 1. Arquivos: ponte JNI + kernel (as tabelas de kernel/gerado/ entram pelo #include)
add_library(${CMAKE_PROJECT_NAME} SHARED
        native-lib.cpp
        kernel/biblia_kernel.c)

# 2. O kernel é C99
set_source_files_properties(kernel/biblia_kernel.c PROPERTIES COMPILE_OPTIONS "-std=c99")

target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${CMAKE_CURRENT_SOURCE_DIR}/kernel)

target_link_libraries(${CMAKE_PROJECT_NAME}
        android
        log)

# 3. PÁGINAS DE 16 KB (Android 15 ou mais novo) — revisão de 28/11/2026
# O que faz: alinha os segmentos LOAD da libbiblia1911.so em 16 KB (0x4000)
#            em vez de 4 KB (0x1000), nas 4 arquiteturas.
# Por quê:   os celulares novos com Android 15+ podem usar páginas de memória
#            de 16 KB; uma .so alinhada em 4 KB não carrega neles e o app fecha.
#            Com 16 KB a mesma .so continua funcionando nos celulares de 4 KB.
#            O alinhamento do .so dentro do APK (zip) já sai em 16 KB pelo
#            AGP 8.7.2 (8.5.1 ou mais novo), sem mudar o empacotamento.
# Fonte:     developer.android.com/guide/practices/page-sizes (NDK 27.0.12077973)
target_link_options(${CMAKE_PROJECT_NAME} PRIVATE
        "-Wl,-z,max-page-size=16384"
        "-Wl,-z,common-page-size=16384")
