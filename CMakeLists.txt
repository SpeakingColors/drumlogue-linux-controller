cmake_minimum_required(VERSION 3.22)
project(DrumlogueController VERSION 0.1.1 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Pure C++ core and its tests (no JUCE needed): ctest, or `sh tests/run.sh`
enable_testing()
add_executable(core_test tests/test_core.cpp)
add_test(NAME core COMMAND core_test ${CMAKE_SOURCE_DIR}/map/params.csv)

# The plugin needs JUCE. CI clones it into third_party/JUCE.
if(EXISTS ${CMAKE_SOURCE_DIR}/third_party/JUCE/CMakeLists.txt)
    add_subdirectory(third_party/JUCE)
    include(FetchContent)
    FetchContent_Declare(cat_ui GIT_REPOSITORY https://github.com/SpeakingColors/cat-ui GIT_TAG main GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(cat_ui)

    juce_add_binary_data(DrumlogueControllerData SOURCES map/params.csv)
    set_target_properties(DrumlogueControllerData PROPERTIES POSITION_INDEPENDENT_CODE ON)

    juce_add_plugin(DrumlogueController
        COMPANY_NAME "Studio 87"
        PLUGIN_MANUFACTURER_CODE Stu8
        PLUGIN_CODE Dl01
        FORMATS VST3 Standalone
        PRODUCT_NAME "drumlogue Controller"
        IS_SYNTH TRUE          # an instrument, like the other controllers: DAWs hide or refuse a plugin without any sound output
        IS_MIDI_EFFECT FALSE
        NEEDS_MIDI_INPUT TRUE
        NEEDS_MIDI_OUTPUT TRUE
        VST3_CATEGORIES Instrument External
        COPY_PLUGIN_AFTER_BUILD FALSE)
    target_sources(DrumlogueController PRIVATE src/Plugin.cpp)
    target_include_directories(DrumlogueController PRIVATE src)
    target_compile_definitions(DrumlogueController PUBLIC JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0 JUCE_DISPLAY_SPLASH_SCREEN=0)
    target_link_libraries(DrumlogueController PRIVATE DrumlogueControllerData cat_ui::cat_ui juce::juce_audio_utils juce::juce_recommended_config_flags juce::juce_recommended_warning_flags)
endif()
