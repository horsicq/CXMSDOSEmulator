cmake_minimum_required(VERSION 3.21)
project(CXMSDOSEmulator VERSION 0.1.0 LANGUAGES C)

include(CTest)
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/CXEmulator/cmake/RetroFrontend.cmake")
    set(CX_EMULATOR_DIR "${CMAKE_CURRENT_SOURCE_DIR}/CXEmulator" CACHE PATH "Directory containing the shared CXEmulator front end")
    set(CX_RETRO_LIBRARIES "${CMAKE_CURRENT_SOURCE_DIR}" CACHE PATH "Directory containing the shared retro libraries")
else()
    set(CX_EMULATOR_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../CXEmulator" CACHE PATH "Directory containing the shared CXEmulator front end")
endif()
include("${CX_EMULATOR_DIR}/cmake/RetroFrontend.cmake")
cx_retro_frontends(CXMSDOSEmulator src/guest.c)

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
