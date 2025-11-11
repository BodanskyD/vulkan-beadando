add_executable(beadando
    beadando.cpp

    grid.cpp
    shader_tooling.cpp
    cactus.cpp
    carriage.cpp
    saloon.cpp
    cloud.cpp
)

target_include_directories(beadando
    PRIVATE ${Vulkan_INCLUDE_DIRS} ${glfw_INCLUDE_DIRS} ${EXTERNALS_BUILD_DIR}
)

target_link_libraries(beadando
    PRIVATE glfw Vulkan::Vulkan imgui vkcourse
)

add_shader(beadando triangle_in.vert SPV_triangle_in_vert)
add_shader(beadando triangle_in.frag SPV_triangle_in_frag)

add_shader(beadando grid.vert SPV_grid_vert)
add_shader(beadando grid.frag SPV_grid_frag)

add_shader(beadando cactus.vert SPV_cactus_vert)
add_shader(beadando cactus.frag SPV_cactus_frag)

add_shader(beadando carriage.vert SPV_carriage_vert)
add_shader(beadando carriage.frag SPV_carriage_frag)

add_shader(beadando saloon.vert SPV_saloon_vert)
add_shader(beadando saloon.frag SPV_saloon_frag)

add_shader(beadando cloud.vert SPV_cloud_vert)
add_shader(beadando cloud.frag SPV_cloud_frag)
