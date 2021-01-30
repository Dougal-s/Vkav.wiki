Modules are made of of one or more layers and a config file(`config`). Each layer is composed of a fragment shader(`frag.spv`) and a vertex shader(`vert.spv`) placed within a directory, and is assigned a number from 1 - the number of layers. The layer number is the same as the name of directory and determines the order in which the shaders are rendered. The fragment shaders and vertex shaders are SPIR-V binary files, which can be compiled from glsl using glslc.

# Fragment Shader
Fragment shaders are a required part of each layer. If written in GLSL they will have the format:
```glsl
#version 450
#extension GL_ARB_separate_shader_objects : enable
#extension GL_GOOGLE_include_directive : enable

layout(constant_id = 0) const int audioSize        = 1;
layout(constant_id = 1) const float smoothingLevel = 0.f;
layout(constant_id = 2) const int width            = 1;
layout(constant_id = 3) const int height           = 1;

layout(set = 0, binding = 0) uniform audioVolume {
	float lVolume;
	float rVolume;
	uint time;
};

layout(set = 0, binding = 1) uniform samplerBuffer lBuffer;
layout(set = 0, binding = 2) uniform samplerBuffer rBuffer;

layout(set = 0, binding = 3) uniform sampler2D backgroundImage;

layout(set = 1, binding = 0) uniform sampler2D moduleImage;

layout(location = 0) out vec4 outColor;

#include "../smoothing/smoothing.glsl"

void main() {
	// ...
}
```

To access smoothed audio data, use `kernelSmoothTexture()` or `mcatSmoothTexture()`, which accept a samplerBuffer and an index. `smoothTexture()` simulates a sampler with address mode VK_SAMPLER_ADDRESS_MODE_MIRRORED_REPEAT. The volume of the left and right audio channels are stored in lVolume and rVolume respectively. The time in milliseconds since the start of the program is stored in time.

# Vertex Shader (Optional)
The vertex shader is not required but can be used to pass per vertex data to the fragment shader. Unlike the fragment shader, the vertex shader does not accept inputs. Instead, per vertex data can be calculated using gl_VertexIndex. A vertex shader will typically resemble the default vertex shader:
```glsl
#version 450
#extension GL_ARB_separate_shader_objects : enable

vec2 positions[6] = vec2[](
	vec2(-1.0f, -1.0f), // top left
	vec2(1.0f, -1.0f),  // top right
	vec2(-1.0f, 1.0f),  // bottom left

	vec2(1.0f, 1.0f),   // bottom right
	vec2(-1.0f, 1.0f),  // bottom left
	vec2(1.0f, -1.0f)   // top right
);

void main() {
	gl_Position = vec4(positions[gl_VertexIndex], 0.0, 1.0);
}
```

# Config File (Optional)
The config file specifies the information that gets passed to the fragment and vertex shaders using a INI like syntax. In the config file there are three separate sections. The global section, the resources section and the parameter section. The default section is the global section and the current section can be set using

```INI
[section_name]
```
section names can also appear on the same line as keys like so:
```INI
[section_name] name = value
```

### Global
The `global` section specifies the following variables:

| Name | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| module | string | "main" | the entry point for the fragment shader |
| vertexCount | integer | 6 | the number of vertices drawn by the vertex shader |

Variables in the global section can be set using the format
```INI
name = value
```
with optional whitespace.

### Resources
The resource section specifies resources which should be passed to the shaders via uniforms.
Each line has the format:
```ini
(id=ID) type name = value
```
ID specifies the binding of the data within descriptor set one.  
Type specifies the type of data being passed through the uniform and can be one of the following.
| type | value format | glsl |
| ---- | ------------ | ---- |
| image | `"path/to/image"` or<br/>`path/to/image` if there is no whitespace | `layout(set = 1, binding = ID) uniform sampler2D name;`

Name must not contain whitespace characters but is otherwise ignored by the parser.

### Parameter
The parameter section specifies parameters values which will be passed to the shaders via specialization constants.
Each parameter has the format:  
```INI
(id=ID) type name = value
```
ID is the specialization constant id used by the shaders.  
type is the variable type, which can be one of the following:
* int
* float

Name must not contain whitespace characters but is otherwise ignored by the parser.  
Value is the value passed to the shaders.

There are some also some predefined parameters passed to the shaders. These are composed of:
| id | name | type | description |
| -- | ---- | ---- | ----------- |
| 0  | audio size | int | the size of the left and right audio buffers |
| 1  | smoothing level | float | how smooth the spectrum should appear.<br/>is typically passed unaltered as the stdDeviation to kernelSmoothTexture() |
| 2  | screen width | int | the width of the viewport in pixels |
| 3  | screen height | int | the height of the viewport in pixels |
| 4  | vertex count | int | the number of vertices drawn by the vertex shader |
| 5-10 | reserved |  | reserved for future use |

### Comments  
Text can be commented out using `#`.
