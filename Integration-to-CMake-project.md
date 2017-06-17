## Step 0: setup ASBindGen
Download and paste `ASBindGen` sources to your repository to special folder (for example, to `dependencies` folder).

**OR**

Each CMake execution clone or update (if it exists) `ASBindGen` using `git`. `ASBindGen` directory can be added to `gitignore` if you choose this way. Example CMake script which does it if `ASBINDGEN_PATH` var not specified:
```cmake
# Setup dependencies.
set (DEPENDENCIES_DIR "dependencies")
file (MAKE_DIRECTORY ${DEPENDENCIES_DIR})

# Setup ASBindGen.
if (NOT ASBINDGEN_PATH)
    set (AS_BIND_GEN_REPO_OWNER "KonstantinTomashevich")
    set (AS_BIND_GEN_REPO_NAME "as-bind-gen")
    if (EXISTS "${CMAKE_SOURCE_DIR}/${DEPENDENCIES_DIR}/${AS_BIND_GEN_REPO_NAME}")
        message (STATUS "Updating ASBindGen dependency...")
        execute_process (COMMAND "git" "pull" "origin" "master"
                         OUTPUT_VARIABLE OUTPUT
                         RESULT_VARIABLE RESULT
                         WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}/${DEPENDENCIES_DIR}/${AS_BIND_GEN_REPO_NAME}")
        if (NOT RESULT EQUAL 0)
            message (FATAL_ERROR "Can not update ASBindGen!")
        endif ()
    else ()
        message (STATUS "Cloning ASBindGen dependency...")
        execute_process (COMMAND "git" "clone" "https://github.com/${AS_BIND_GEN_REPO_OWNER}/${AS_BIND_GEN_REPO_NAME}.git"
                         OUTPUT_VARIABLE OUTPUT
                         RESULT_VARIABLE RESULT
                         WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}/${DEPENDENCIES_DIR}")
        if (NOT RESULT EQUAL 0)
            message (FATAL_ERROR "Can not clone ASBindGen!")
        endif ()
    endif ()
    set (AS_BIND_GEN_SCRIPT "./${DEPENDENCIES_DIR}/${AS_BIND_GEN_REPO_NAME}/Main.lua")
else ()
    set (AS_BIND_GEN_SCRIPT "${ASBINDGEN_PATH}/Main.lua")
endif ()
```
## Step 1: write ASBindGen configuration file
You can create CMake template file for configuration (like [this](https://github.com/KonstantinTomashevich/as-bin-gen-sample-project/blob/master/ASBindGenConfiguration.lua.cmake)) and then write headers list to it using `configure_file`:
```cmake
set (SAMPLE_PROJECT_HEADERS_LIST )
set (IS_FIRST_ITEM 1)
foreach (HEADER ${H_FILES})
    if (NOT IS_FIRST_ITEM)
        set (START ",\n    ")
    else ()
        set (IS_FIRST_ITEM 0)
        set (START "    ")
    endif ()
    set (SAMPLE_PROJECT_HEADERS_LIST "${SAMPLE_PROJECT_HEADERS_LIST}${START}\"${HEADER}\"")
endforeach ()
configure_file (${CMAKE_SOURCE_DIR}/ASBindGenConfiguration.lua.cmake ${CMAKE_SOURCE_DIR}/ASBindGenConfiguration.lua)
```
## Step 2: setup ASBindGen custom target
```cmake
add_custom_target (SampleProjectASBindGen
                    COMMAND ${LUA} ${AS_BIND_GEN_SCRIPT} "ASBindGenConfiguration.lua" "${CMAKE_BINARY_DIR}/ASBindGen.log"
                    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
                    COMMENT "Generating Angel Script bindings for SampleProject via ASBindGen..."
                    VERBATIM)
add_dependencies (SampleProject SampleProjectASBindGen)
```
## Notes about [ScaffoldUnwrapper](https://github.com/KonstantinTomashevich/scaffold-unwrapper)
1. `ASBindGen` target should be defined before `ScaffoldUnwrapper` targets.
2. `ASBindGen` target should be executed after `ScaffoldUnwrapper` targets. It means that `ScaffoldUnwrapper` targets should be dependencies of `ASBindGen` target.
