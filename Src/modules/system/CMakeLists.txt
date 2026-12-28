# Copyright (C) 2023 Dmitry Ponomarev <ponomarevda96@gmail.com>
# Distributed under the terms of the GPL v3 license, available in the file LICENSE.

# Include guard
if(SYSTEM_MODULE_DIR)
    return()
endif()
set(SYSTEM_MODULE_DIR ${CMAKE_CURRENT_LIST_DIR})

list(APPEND APPLICATION_HEADERS
    ${CMAKE_CURRENT_LIST_DIR}
)

list(APPEND APPLICATION_SOURCES
    ${CMAKE_CURRENT_LIST_DIR}/main.cpp
)

if(USE_PLATFORM_NODE_V3)
    set(PARAMS_SYSTEM_CAN_TERMINATOR params_can_terminator_enabled.yaml)
else()
    set(PARAMS_SYSTEM_CAN_TERMINATOR params_can_terminator_reserved.yaml)
endif()

set(system_params "${CMAKE_CURRENT_LIST_DIR}/params_common.yaml")
if(DEFINED NC_DEFAULT_NODE_ID)
    if(NOT NC_DEFAULT_NODE_ID MATCHES "^[1-9][0-9]*$" OR NC_DEFAULT_NODE_ID GREATER 126)
        message(FATAL_ERROR "NC_DEFAULT_NODE_ID must be in 1..126")
    endif()
    # Generate the descriptor default so factory reset and GetSet agree with first boot.
    set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${system_params}")
    execute_process(
        COMMAND python -c "import sys, yaml
with open(sys.argv[1]) as source:
    params = yaml.safe_load(source)
params['uavcan.node.id']['default'] = int(sys.argv[2])
yaml.safe_dump(params, sys.stdout, sort_keys=False)"
            "${system_params}" "${NC_DEFAULT_NODE_ID}"
        OUTPUT_FILE "${CMAKE_CURRENT_BINARY_DIR}/params_common.yaml"
        COMMAND_ERROR_IS_FATAL ANY)
    set(system_params "${CMAKE_CURRENT_BINARY_DIR}/params_common.yaml")
endif()

list(APPEND LIBPARAMS_PARAMS
    ${system_params}
    ${CMAKE_CURRENT_LIST_DIR}/${PARAMS_SYSTEM_CAN_TERMINATOR}
    ${CMAKE_CURRENT_LIST_DIR}/params_protocol_${CAN_PROTOCOL}.yaml
    ${CMAKE_CURRENT_LIST_DIR}/params_bootloader_reserved.yaml
)

include(${ROOT_DIR}/Src/peripheral/led/CMakeLists.txt)
