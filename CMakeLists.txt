cmake_minimum_required(VERSION 3.31.5 FATAL_ERROR)

# Version
set(SLIM_VERSION_MAJOR "1")
set(SLIM_VERSION_MINOR "4")
set(SLIM_VERSION_PATCH "1")
set(SLIM_VERSION "${SLIM_VERSION_MAJOR}.${SLIM_VERSION_MINOR}.${SLIM_VERSION_PATCH}")

set(PROJECT_NAME slim)
project(${PROJECT_NAME} VERSION ${SLIM_VERSION})

#Pretty colors
set(CMAKE_COLOR_MAKEFILE ON)
#Dont force verbose
set(CMAKE_VERBOSE_MAKEFILE ON)
#Include current dir
set(CMAKE_INCLUDE_CURRENT_DIR TRUE)

INCLUDE(CheckIncludeFile)
INCLUDE(CheckCCompilerFlag)
INCLUDE(CheckCXXCompilerFlag)
INCLUDE(CheckTypeSize)
INCLUDE(GNUInstallDirs)

message(STATUS "--")
message(STATUS "PREFIX=${CMAKE_INSTALL_PREFIX}")
message(STATUS "FULL_DATADIR=${CMAKE_INSTALL_FULL_DATADIR}")
message(STATUS "FULL_LIBDIR=${CMAKE_INSTALL_FULL_LIBDIR}")
message(STATUS "FULL_SYSCONFDIR=${CMAKE_INSTALL_FULL_SYSCONFDIR}")
message(STATUS "--")
message(STATUS "DATADIR=${CMAKE_INSTALL_DATADIR}")
message(STATUS "LIBDIR=${CMAKE_INSTALL_LIBDIR}")
message(STATUS "SYSCONFDIR=${CMAKE_INSTALL_SYSCONFDIR}")

set(PKGDATADIR "${CMAKE_INSTALL_FULL_DATADIR}/slim" CACHE PATH "slim data installation directory")
set(SYSCONFDIR "${CMAKE_INSTALL_FULL_SYSCONFDIR}" CACHE PATH "configuration file installation directory")
set(SYSTEMDDIR "${CMAKE_INSTALL_FULL_LIBDIR}/systemd" CACHE PATH "Systemd installation directory")

message(STATUS "--")
message(STATUS "PKGDATADIR ${PKGDATADIR}")
message(STATUS "SYSCONFDIR ${SYSCONFDIR}")
message(STATUS "SYSTEMDDIR ${SYSTEMDDIR}")
message(STATUS "--")

if(${CMAKE_SYSTEM_NAME} MATCHES "FreeBSD" OR
		${CMAKE_SYSTEM_NAME} MATCHES "NetBSD" OR
		${CMAKE_SYSTEM_NAME} MATCHES "OpenBSD"
		)
	option(NEEDS_BASENAME "do not have standard basename" ON)
else()
	option(HAVE_SHADOW "have shadow" ON)
endif()

include_directories("${CMAKE_SOURCE_DIR}/src")

set(SLiM_path "${CMAKE_SOURCE_DIR}/src/bin/SLiM")
set(SLiMLock_path "${CMAKE_SOURCE_DIR}/src/bin/SLiMLock")
set(libSLiM_path "${CMAKE_SOURCE_DIR}/src/lib/libSLiM")

# source 
set(slim_srcs
	${SLiM_path}/main.cpp
	${SLiM_path}/app.cpp
	${SLiM_path}/numlock.cpp
	${SLiM_path}/switchuser.cpp
)

if(USE_CONSOLEKIT)
	set(slim_srcs ${slim_srcs} ${SLiM_path}/Ck.cpp)
endif(USE_CONSOLEKIT)

set(slimlock_srcs
	${SLiMLock_path}/slimlock.cpp
)

set(common_srcs
	${libSLiM_path}/cfg.cpp
	${libSLiM_path}/image.cpp
	${libSLiM_path}/log.cpp
	${libSLiM_path}/panel.cpp
	${libSLiM_path}/util.cpp
)

if(USE_PAM)
	set(common_srcs ${common_srcs} ${libSLiM_path}/PAM.cpp)
    # used to always build slimlock if we are using PAM. Removed as per Devuan
    # set(BUILD_SLIMLOCK 1)
endif(USE_PAM)

# Build common library
set(BUILD_SHARED_LIBS ON CACHE BOOL "Build shared libraries")

if (BUILD_SHARED_LIBS)
	message(STATUS "Enable shared library building")
	add_library(libslim ${common_srcs})
else(BUILD_SHARED_LIBS)
	message(STATUS "Disable shared library building")
	add_library(libslim STATIC ${common_srcs})
endif(BUILD_SHARED_LIBS)

add_executable(slim ${slim_srcs})
if(BUILD_SLIMLOCK)
    add_executable(slimlock ${slimlock_srcs})
endif(BUILD_SLIMLOCK)

#Set the custom CMake module directory where our include/lib finders are
set(CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake/modules")

find_package(X11 REQUIRED)
find_package(Freetype REQUIRED)
find_package(JPEG REQUIRED)
find_package(PNG REQUIRED)

# Fontconfig
set(FONTCONFIG_DIR ${CMAKE_MODULE_PATH})
find_package(FONTCONFIG REQUIRED)
if(FONTCONFIG_FOUND)
	message("\tFontConfig Found")
	target_link_libraries(slim ${FONTCONFIG_LIBRARY})
	include_directories(${FONTCONFIG_INCLUDE_DIR})
endif(FONTCONFIG_FOUND)

# PAM
if(USE_PAM)
	message("\tPAM Enabled")
	find_package(PAM)
	if(PAM_FOUND)
		message("\tPAM Found")
		option(USE_PAM "use PAM" ON)
		target_link_libraries(slim ${PAM_LIBRARY})
		target_link_libraries(libslim ${PAM_LIBRARY})
		if(BUILD_SLIMLOCK)
			target_link_libraries(slimlock ${PAM_LIBRARY})
		endif(BUILD_SLIMLOCK)
		include_directories(${PAM_INCLUDE_DIR})
	else(PAM_FOUND)
		message("\tPAM Not Found")
	endif(PAM_FOUND)
else(USE_PAM)
	message("\tPAM disabled")
endif(USE_PAM)

# ConsoleKit
if(USE_CONSOLEKIT)
	find_package(CkConnector)
	message("\tConsoleKit Enabled")
	if(CKCONNECTOR_FOUND)
		message("\tConsoleKit Found")
		# DBus check
		find_package(DBus REQUIRED)
		if(DBUS_FOUND)
			message("\tDBus Found")
			target_link_libraries(slim ${DBUS_LIBRARIES})
			include_directories(${DBUS_ARCH_INCLUDE_DIR})
			include_directories(${DBUS_INCLUDE_DIR})
			option(USE_CONSOLEKIT "use CONSOLEKIT" ON)
			target_link_libraries(slim ${CKCONNECTOR_LIBRARIES})
			include_directories(${CKCONNECTOR_INCLUDE_DIR})
		else(DBUS_FOUND)
			message("\tDBus Not Found")
		endif(DBUS_FOUND)
	else(CKCONNECTOR_FOUND)
		message("\tConsoleKit Not Found")
		message("\tConsoleKit disabled")
	endif(CKCONNECTOR_FOUND)
else(USE_CONSOLEKIT)
	message("\tConsoleKit disabled")
endif(USE_CONSOLEKIT)

# system librarys
find_library(M_LIB m)
find_library(RT_LIB rt)
find_library(CRYPTO_LIB crypt)
find_package(Threads)

configure_file(
	${CMAKE_CURRENT_SOURCE_DIR}/cmake/config.h.in
	${CMAKE_CURRENT_BINARY_DIR}/config.h
	@ONLY
)

#Set up include dirs with all found packages
include_directories(
	${X11_INCLUDE_DIR}
	${X11_Xft_INCLUDE_PATH}
	${X11_Xrender_INCLUDE_PATH}
	${X11_Xrandr_INCLUDE_PATH}
	${FREETYPE_INCLUDE_DIRS}
	${X11_Xmu_INCLUDE_PATH}
	${ZLIB_INCLUDE_DIR}
	${JPEG_INCLUDE_DIR}
	${PNG_INCLUDE_DIR}
)

target_link_libraries(libslim
	${RT_LIB}
	${X11_Xft_LIB}
	${X11_Xrandr_LIB}
	${JPEG_LIBRARIES}
	${PNG_LIBRARIES}
)

#Set up library with all found packages for slim
target_link_libraries(slim
	${M_LIB}
	${RT_LIB}
	${CRYPTO_LIB}
	${X11_X11_LIB}
	${X11_Xft_LIB}
	${X11_Xrender_LIB}
	${X11_Xrandr_LIB}
	${X11_Xmu_LIB}
	${FREETYPE_LIBRARY}
	${JPEG_LIBRARIES}
	${PNG_LIBRARIES}
    libslim
)

if(BUILD_SLIMLOCK)
    #Set up library with all found packages for slimlock
    target_link_libraries(slimlock
        ${M_LIB}
        ${RT_LIB}
        ${CRYPTO_LIB}
        ${X11_X11_LIB}
        ${X11_Xft_LIB}
        ${X11_Xrender_LIB}
        ${X11_Xrandr_LIB}
        ${X11_Xmu_LIB}
        ${X11_Xext_LIB}
        ${FREETYPE_LIBRARY}
        ${JPEG_LIBRARIES}
        ${PNG_LIBRARIES}
        ${CMAKE_THREAD_LIBS_INIT}
        libslim
    )
endif(BUILD_SLIMLOCK)

####### install
# slim
install(TARGETS slim RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})

if (BUILD_SHARED_LIBS)
	set_target_properties(libslim PROPERTIES
		OUTPUT_NAME slim
		SOVERSION ${SLIM_VERSION})

	install(TARGETS libslim
		LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
		ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
	)
endif (BUILD_SHARED_LIBS)

#slimlock
if(BUILD_SLIMLOCK)
	install(TARGETS slimlock RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR} PERMISSIONS OWNER_READ OWNER_WRITE OWNER_EXECUTE GROUP_READ GROUP_EXECUTE WORLD_READ WORLD_EXECUTE SETUID)
endif(BUILD_SLIMLOCK)

add_subdirectory(data)
add_subdirectory(doc)
