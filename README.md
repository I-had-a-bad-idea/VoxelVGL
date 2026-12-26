# VoxelVGL
A "fork" of VGL, that focuses on Voxel games.   
There are changes in this "fork", that could not be added to VGL without breaking it for everthing except voxel games.  

If you just need a normal rendering library, have a look at [VGL](https://github.com/I-had-a-bad-idea/VGL).

## Fork part

1. Clone this repo
2. Add VGL as a remote (`git remote add upstream https://github.com/I-had-a-bad-idea/VGL.git`)
3. Now you can fetch/merge from VGL (`upstream`)
4. and push to this fork (`origin`)

## Changes in this fork

### Vertices
Each Vertex now has a new atttribute `atlas_tile`, that can be used to allow for greedy meshing without stretched textures.     
Instead of `glm::vec3`s/`glm::vec2` for the position, normal and uv, it instead uses a `uint32_t` for all fields (making the whole Vertex smaller). This does mean, that you have to pack your values into 32bits, instead of just setting them.     

### Scenes
Object count has ben increased to 16276 (from 4096) to allow for a lot of chunks (if you don't combine them).       
Max texture count has been reduced to 1024 (from 4096), since you probably won't need so many.      
> Both of these can be changed (at the cost of a bit of memory), but for most cases this should be enough

### Mesh loading
Mesh loading from an `.obj` file is no longer supported, as due to the [changes to the vertices](#vertices)

### Rendering pipeline
The `maxAnistropy` in the pipeline was set to 16.0 instead of 8.0m to reduce blur and aliasing.



## Overview
- [VoxelVGL](#voxelvgl)
  - [Fork part](#fork-part)
  - [Changes in this fork](#changes-in-this-fork)
    - [Vertices](#vertices)
    - [Scenes](#scenes)
    - [Mesh loading](#mesh-loading)
    - [Rendering pipeline](#rendering-pipeline)
  - [Overview](#overview)
  - [Including the library](#including-the-library)
  - [Usage](#usage)
    - [Axes](#axes)
    - [Example file](#example-file)
    - [Configuring the light](#configuring-the-light)
    - [Configuring the clear color](#configuring-the-clear-color)
    - [Object visibility](#object-visibility)
    - [Loading meshes directly from mesh data](#loading-meshes-directly-from-mesh-data)
    - [Near and far plane](#near-and-far-plane)
    - [Using a custom SDL window](#using-a-custom-sdl-window)
    - [Wireframe mode](#wireframe-mode)
    - [Choosing the device](#choosing-the-device)
    - [Camera frustum](#camera-frustum)
  - [Licenses for textures under asses/Textures](#licenses-for-textures-under-assestextures)

<img src="images/monkeys.png" alt="Image" width="700" height="400">

## Including the library
1. Download the [latest release](https://github.com/I-had-a-bad-idea/VGL/releases/latest)
2. Unpack the zip
3. Set your compiler to include the `include/` directory (`-Ipath/to/folder/include`)
4. You also have to include the `include/ktx/include` directory (sorry, cant make it work with only one)
5. Link the `VGL` (`-Lpath/to/VGL \` & `-l:VGL.a`)
6. [Use](#usage) it for your project

## Usage

### Axes
> Beware once the camera is rotated this will change, as these are global coordinate systems

- -z is forward
- +x is right
- +y is up (as it should be)


### Example file

> See the `test.cpp` file

A minimal usage file could look like this
```cpp

// Includes from the VulkanGraphicsLib
#include <VGL/renderer.h>
#include <VGL/object.h>

#include <iostream>


int main() {
    std::cout << "Starting...\n";
    Renderer renderer("Test", 1280, 720, true, nullptr, false, UINT32_MAX); // Create a renderer with window dimensions + capture mouse
    Scene scene; // A scene is used to group objects
    
    // Load meshes, textures and shaders
    std::cout << "Loading resources...\n";
    Mesh monkey_mesh = renderer.load_mesh("assets/monkey.obj"); // Currently only .obj is supported
    Texture gravel_texture = renderer.load_texture("assets/Textures/Gravel.ktx"); // Currently only .ktx (as it is a format the GPU likes)
    std::cout << "Loading shader...\n";
    Shader shader = renderer.load_shader("assets/shader.slang"); // The slang compiler is included in the library and shaders will be compiled when loaded
    std::cout << "Creating material...\n";
    // Create a material for gravel
    Material gravel_material(&gravel_texture, &shader); // Create a material from a texture and a shader

    // Create object(s) (mesh, material, position, rotation)
    Object monkey(&monkey_mesh, &gravel_material, glm::vec3(0.0f, 0.0f, 0.0f), glm::vec3(0.0f, 0.0f, 0.0f)); 
    Object monkey_right(&monkey_mesh, &gravel_material, glm::vec3(2.0f, 0.0f, 0.0f), glm::vec3(0.0f, 0.0f, 0.0f));
    Object monkey_left(&monkey_mesh, &gravel_material, glm::vec3(-2.0f, 0.0f, 0.0f), glm::vec3(0.0f, 0.0f, 0.0f));
    Object monkey_up(&monkey_mesh, &gravel_material, glm::vec3(0.0f, 2.0f, 0.0f), glm::vec3(0.0f, 0.0f, 0.0f));
    Object monkey_down(&monkey_mesh, &gravel_material, glm::vec3(0.0f, -2.0f, 0.0f), glm::vec3(0.0f, 0.0f, 0.0f));


    std::cout << "Adding object(s) to scene...\n";
    // Add objects to scene
    scene.add_object_to_scene(&monkey);
    scene.add_object_to_scene(&monkey_right);
    scene.add_object_to_scene(&monkey_left);
    scene.add_object_to_scene(&monkey_up);
    scene.add_object_to_scene(&monkey_down);

    scene.cam_pos = glm::vec3(0.0f, 0.0f, 10.0f);

    glm::vec3 camera_velocity(0.0f);
    float move_speed = 5.0f;
    float mouse_sensitivity = 0.0025f;
    float pitch = 0.0f;

    std::cout << "Starting rendering..." << std::endl;
    uint64_t last_time{ SDL_GetTicks() }; // this is only FPS metrics related stuff
    uint64_t fps_update_time{ last_time };
    uint32_t frame_count{ 0 };
    bool quit{ false };
    while (!quit) {
        uint64_t now = SDL_GetTicks();
        float elapsed_time{ (now - last_time) / 1000.0f };
        last_time = now;

        renderer.render_scene(scene); // Render the scene
        ++frame_count;
        // More FPS stuff
        if (now - fps_update_time >= 1000) {
            float fps{ static_cast<float>(frame_count) / ((now - fps_update_time) / 1000.0f) };
            std::cout << "FPS: " << fps << '\n';
            frame_count = 0;
            fps_update_time = now;
        }
        // Update your scene (e.g. rotate the monkeys)
        monkey.rotation.z += elapsed_time;
        monkey_right.rotation.y += elapsed_time;
        monkey_left.rotation.y -= elapsed_time;
        monkey_up.rotation.x += elapsed_time;
        monkey_down.rotation.x -= elapsed_time;

        // Input
        const bool* keys = SDL_GetKeyboardState(nullptr);

        camera_velocity = glm::vec3(0.0f);
        glm::mat4 camera_transform = glm::translate(
            glm::mat4(1.0f),
            scene.cam_pos
        ) * glm::mat4_cast(scene.cam_orientation);
        glm::vec3 forward = glm::normalize(glm::vec3(
            camera_transform * glm::vec4(0.0f, 0.0f, -1.0f, 0.0f)
        ));
        glm::vec3 right = glm::normalize(glm::vec3(
            camera_transform * glm::vec4(1.0f, 0.0f, 0.0f, 0.0f)
        ));
        
        // Forward / backward
        if (keys[SDL_SCANCODE_W])
            camera_velocity.z += 1.0f;

        if (keys[SDL_SCANCODE_S])
            camera_velocity.z -= 1.0f;

        // Left / right
        if (keys[SDL_SCANCODE_A])
            camera_velocity.x -= 1.0f;

        if (keys[SDL_SCANCODE_D])
            camera_velocity.x += 1.0f;

        // Normalize so diagonal movement is not faster
        if (glm::length(camera_velocity) > 0.0f)
            camera_velocity = glm::normalize(camera_velocity);
    

        // Apply movement
        scene.cam_pos += forward * camera_velocity.z * move_speed * elapsed_time;
        scene.cam_pos += right * camera_velocity.x * move_speed * elapsed_time;

        if (keys[SDL_SCANCODE_ESCAPE]) {
            quit = true;
        }

        for (SDL_Event event; SDL_PollEvent(&event);) {
            // Exit loop if the application is about to close
            if (event.type == SDL_EVENT_QUIT) {
                quit = true;
                break;
            }

            if (event.type == SDL_EVENT_MOUSE_MOTION) {
                float mouse_x = (float)event.motion.xrel;
                float mouse_y = (float)event.motion.yrel;

                float next_pitch = glm::clamp(
                    pitch - mouse_y * mouse_sensitivity,
                    -glm::radians(89.0f),
                    glm::radians(89.0f)
                );
                float pitch_delta = next_pitch - pitch;
                pitch = next_pitch;

                scene.cam_orientation = glm::normalize(
                    glm::angleAxis(-mouse_x * mouse_sensitivity, glm::vec3(0.0f, 1.0f, 0.0f))
                    * scene.cam_orientation
                );
                glm::vec3 camera_right = scene.cam_orientation * glm::vec3(1.0f, 0.0f, 0.0f);
                scene.cam_orientation = glm::normalize(
                    glm::angleAxis(pitch_delta, camera_right)
                    * scene.cam_orientation
                );

                scene.cam_rot = glm::eulerAngles(scene.cam_orientation);
            }

            // Zooming with the mouse wheel 
            if (event.type == SDL_EVENT_MOUSE_WHEEL) {
                scene.cam_pos += forward * (float)event.wheel.y * move_speed * 0.1f;
            }
        }
    }

    // If you plan on using the scene, but want to delete an object
    scene.remove_object_from_scene(&monkey); // only removes the object reference from the scene, does not delete the object

    // Destroy resources (you are fully responsible for the objects)
    renderer.destroy_mesh(monkey_mesh);
    renderer.destroy_texture(gravel_texture);
    renderer.destroy_shader(shader);

    renderer.destroy();

    // Alternativly let the OS do this (not nice or clean)

    std::cout << "Ending...\n";
    return 0;
}

```

### Configuring the light
Simply change `scene.light_pos`.

### Configuring the clear color
If you dont want it to be black, just set it via `scene.clear_color`

### Object visibility
You can hide objects, by setting their `visible` member to false.

### Loading meshes directly from mesh data
Instead of loading meshes from `.obj` files, you can also load them directly from generated MeshData.
Simply fill the MeshData and then call `renderer.load_mesh(mesh_data);`.


```cpp
class MeshData {
    public:
        std::vector<Vertex> vertices {};
        std::vector<uint32_t> indices {};
};
```

### Near and far plane
You can configure the near and far plane of the camera in the `Scene` class. The default values are 0.1f for the near plane and 32.0f for the far plane. You can change these values by setting the `near_plane` and `far_plane` members of the `Scene` class.

### Using a custom SDL window
You can use a custom SDL-Window. It has to be Vulkan compatible (simply use the `SDL_WINDOW_VULKAN` flag).
To use your own window, pass it to the renderer, when creating it:

```cpp
Renderer renderer("Test", 1280, 720, true, your_window); // Create a renderer with window dimensions + capture mouse
```

### Wireframe mode
You can use wireframe mode to see the triangles, instead of them being filled out.
Simply set the argument to true when creating the renderer:

```cpp
Renderer renderer("Test", 1280, 720, false, your_window, true); // Create a renderer with window dimensions + wireframe mode enabled
```

### Choosing the device
You can choose the device used, by passing the device index when creating the renderer.
(device referes to the GPU you want to use, as some systems may have multiple GPUs).

```cpp
Renderer renderer("Test", 1280, 720, false, nullptr, false, 1); // Create a renderer with specified device
```

### Camera frustum
The camera frustum can be found under `scene.frustum`. It gets updated each frame by the renderer.      
If you want to do frustum culling, you can also use the `sphere_in_frustum()` function:

```cpp
#include <VGL/math.h>

bool in_frustum = sphere_in_frustum(scene.frustum, center, radius)
```

## Licenses for textures under asses/Textures
<Gravel 041> <Grass 005> from ambientCG.com, licensed under the Creative Commons CC0 1.0 Universal License.         
Links to the textures on ambientCG.com are next to the textures.
