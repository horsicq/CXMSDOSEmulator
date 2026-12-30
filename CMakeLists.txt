cmake_minimum_required(VERSION 3.21)
project(CXMSDOSEmulator VERSION 0.1.0 LANGUAGES C)

include(CTest)
set(_cx_frontend_dir "${CMAKE_CURRENT_SOURCE_DIR}/dep/xxemul")
if(NOT EXISTS "${_cx_frontend_dir}/cmake/RetroFrontend.cmake")
    set(_cx_frontend_dir "${CMAKE_CURRENT_SOURCE_DIR}/../_mylibs/xxemul")
endif()
set(CX_EMULATOR_DIR "${_cx_frontend_dir}" CACHE PATH "Directory containing the shared CXEmulator front end")
unset(_cx_frontend_dir)
include("${CX_EMULATOR_DIR}/cmake/RetroFrontend.cmake")
cx_retro_frontends(CXMSDOSEmulator dos_guest.c)

include(GNUInstallDirs)
install(FILES
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_ACE.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_AIN.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_ARJ.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_BSN.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_ChSFX.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_Compaq_SoftPaq.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_LHarc.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_NoGate_PAK.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_PKARC.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_PKZIP-SFX.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_RTPatch_SFX.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_Squeeze.ds
    ${CX_RETRO_LIBRARIES}/xxdebugscript/debugscripts/MSDOS/sfx_SWAG.ds
    DESTINATION "${CMAKE_INSTALL_DATADIR}/xxdebugscript/debugscripts/MSDOS")

if(BUILD_TESTING AND TARGET CXMSDOSEmulator)
    find_program(WCL386_EXECUTABLE wcl386)
    find_file(DOS4GW_EXECUTABLE NAMES dos4gw.exe DOS4GW.EXE HINTS "$ENV{WATCOM}/binw")
    if(WCL386_EXECUTABLE AND DOS4GW_EXECUTABLE)
        add_test(NAME CXMSDOSEmulator.NestedDPMI COMMAND "${CMAKE_COMMAND}"
            "-DWCL=${WCL386_EXECUTABLE}" "-DDOS4GW=${DOS4GW_EXECUTABLE}"
            "-DEMULATOR=$<TARGET_FILE:CXMSDOSEmulator>"
            -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/nested.cmake")
    endif()
endif()
