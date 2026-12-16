cmake_minimum_required(VERSION 3.30)
project(kwxRust LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Use the published prebuilt kwxFFI + wxWidgets bundle instead of fetching and
# compiling them from source. Set to OFF to build from source, or to the path
# of an already-extracted bundle to skip the download.
option(KWXFFI_USE_PREBUILT "Use the prebuilt kwxFFI + wxWidgets bundle" ON)

include(FetchContent)

#-----------------------------------------------------------------------------
# Fetch kwxFFI (which includes wxWidgets)
#-----------------------------------------------------------------------------
FetchContent_Declare(kwxFFI
    GIT_REPOSITORY https://github.com/KeyWorksRW/kwxFFI.git
    GIT_TAG origin/main
    GIT_SHALLOW TRUE
    UPDATE_DISCONNECTED FALSE  # Explicitly enable updates
)

#-----------------------------------------------------------------------------
# Download the prebuilt bundle for this toolchain lane when KWXFFI_USE_PREBUILT
# is the boolean ON (the default) rather than a path to an extracted bundle.
#-----------------------------------------------------------------------------
if(KWXFFI_USE_PREBUILT MATCHES "^([Oo][Nn]|[Tt][Rr][Uu][Ee]|[Yy][Ee][Ss]|1)$")
    if(MSVC)
        set(kwxffi_prebuilt_lane win-msvc)
    else()
        set(kwxffi_prebuilt_lane win-clang)
    endif()
    message(STATUS "Downloading prebuilt kwxFFI bundle (${kwxffi_prebuilt_lane}) ...")
    FetchContent_Declare(kwxffi_prebuilt
        URL https://github.com/KeyWorksRW/kwxFFI/releases/download/kwxffi-${kwxffi_prebuilt_lane}-latest/kwxffi-${kwxffi_prebuilt_lane}-Release.tar.xz
        DOWNLOAD_NO_PROGRESS TRUE
    )
    FetchContent_MakeAvailable(kwxffi_prebuilt)
    set(KWXFFI_USE_PREBUILT "${kwxffi_prebuilt_SOURCE_DIR}" CACHE PATH
        "Extracted prebuilt kwxFFI + wxWidgets tree" FORCE)
endif()

FetchContent_MakeAvailable(kwxFFI)

#-----------------------------------------------------------------------------
# Override kwxFFI output to place libs in project lib/ directory
#-----------------------------------------------------------------------------
if(NOT KWXFFI_USE_PREBUILT)
    set_target_properties(kwxFFI PROPERTIES
        ARCHIVE_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/lib/$<CONFIG>"
        LIBRARY_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/lib/$<CONFIG>"
        RUNTIME_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/bin/$<CONFIG>"
    )
endif()

#-----------------------------------------------------------------------------
# Print build configuration
#-----------------------------------------------------------------------------
message(STATUS "kwxRust CMake Configuration:")
message(STATUS "  Library output: ${PROJECT_SOURCE_DIR}/lib/$<CONFIG>")
if(KWXFFI_USE_PREBUILT)
    message(STATUS "  kwxFFI uses the prebuilt bundle at ${KWXFFI_USE_PREBUILT}")
else()
    message(STATUS "  kwxFFI will be built via FetchContent")
    message(STATUS "  wxWidgets will be built via kwxFFI's FetchContent")
endif()
