cmake_minimum_required(VERSION 4.3)
project(libiconv VERSION 1.18)
if(WIN32)
  install(FILES iconv.h DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
  install(FILES x64/ReleaseStatic/libiconvStatic.lib DESTINATION ${CMAKE_INSTALL_LIBDIR})
  file(GLOB dbgFiles x64/DebugStatic/libiconvStaticD.*)
  install(FILES ${dbgFiles} DESTINATION ${CMAKE_INSTALL_LIBDIR})
  xpPrebuiltComponent(libiconv TYPE archive
    LOCATION "${CMAKE_INSTALL_LIBDIR}/libiconvStatic${CMAKE_STATIC_LIBRARY_SUFFIX}"
    LOCATION_DEBUG "${CMAKE_INSTALL_LIBDIR}/libiconvStaticD${CMAKE_STATIC_LIBRARY_SUFFIX}"
    LINK_LANGUAGES c INCLUDES ${CMAKE_INSTALL_INCLUDEDIR}
    )
else()
  xpPrebuiltComponent(libiconv TYPE interface REQUIRES Iconv::Iconv)
  string(JOIN "\n" EXT2
    "find_package(Iconv REQUIRED)"
    ""
    )
endif()
if(COMMAND xpExternPackage)
  xpExternPackage(LIBRARIES ${PROJECT_NAME}
    BASE v0 XPDIFF "bin"
    WEB "https://www.gnu.org/software/libiconv/" UPSTREAM "github.com/pffang/libiconv-for-Windows/releases/tag/1.18-eed6782"
    DESC "character set conversion library"
    LICENSE "[LGPL-2.1-or-later](https://savannah.gnu.org/projects/libiconv/ 'GNU Lesser General Public License v2.1 or later')"
    )
endif()
