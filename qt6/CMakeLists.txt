set(QT_MAJOR_VERSION 6)

include(KDEInstallDirs6)
include(KDECMakeSettings)

set(_qt6_comps Widgets DBus QuickControls2)
if(WITH_WAYLAND)
    list(APPEND _qt6_comps WaylandClient)
endif()
find_package(Qt6 ${QT_MIN_VERSION} CONFIG REQUIRED ${_qt6_comps})

find_package(Qt6GuiPrivate ${QT_MIN_VERSION} REQUIRED NO_MODULE)

# https://bugreports.qt.io/browse/QTBUG-114706
add_library(Qt::Core ALIAS Qt6::Core)
add_library(Qt::Network ALIAS Qt6::Network)
add_library(Qt::OpenGL ALIAS Qt6::OpenGL)
add_library(Qt::Gui ALIAS Qt6::Gui)
add_library(Qt::PlatformModuleInternal ALIAS Qt6::PlatformModuleInternal)

find_package(KF6 ${KF6_MIN_VERSION} REQUIRED COMPONENTS
                ColorScheme Config GuiAddons I18n IconThemes
                KIO Notifications StatusNotifierItem
                WindowSystem
)

ecm_set_disabled_deprecation_versions(QT 5.15.2
    KF 5.101
)

ki18n_install(../po)

add_subdirectory(src)
if(BUILD_TESTING)
    add_subdirectory(autotests)
    add_subdirectory(tests)
endif()
