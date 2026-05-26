cmake_minimum_required(VERSION 3.19)
project(EvilChess LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets)

qt_standard_project_setup()

qt_add_executable(EvilChess
    WIN32 MACOSX_BUNDLE
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
    board.h board.cpp
    model.h model.cpp
    spot.h spot.cpp
    piece.h piece.cpp
)

target_link_libraries(EvilChess
    PRIVATE
        Qt::Core
        Qt::Widgets
)

install(TARGETS EvilChess
    BUNDLE  DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

qt_generate_deploy_app_script(
    TARGET EvilChess
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
