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

```TOML
[section_name]
```
section names can also appear on the same line as keys
```TOML
[section_name]
```

### Global
The `global` section specifies the following variables:

| Name | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| module | string | "main" | the entry point for the fragment shader |
| vertexCount | integer | 6 | the number of vertices drawn by the vertex shader |



### Resources
The resource section specifies resources which should be passed to the shaders via uniforms.

Each setting has the format:  
`(id=ID) VAR_TYPE VAR_NAME = VAR_VALUE`  
ID is the specialization constant id used by the fragment shader. VAR_TYPE is the variable type, either a float or int. VAR_NAME is the name of the setting; however, VAR_NAME is ignored as ID is used to identify the setting. Finally, VAR_VAL is the value used by the fragment shader.  
Specialization constants are also used to pass global settings to the shader. These are composed of:
* id=0 audio size
* id=1 smoothing level
* id=2 screen width
* id=3 screen height
* id=4 vertex count
* id=5-10 reserved for future use

There are also predefined settings that can be set in the config file:
* module="ENTRY_POINT" (allows the user to set an entry point for the fragment shader)
* vertexCount=VERTEX_COUNT" (sets the number of vertices to render. default is 6.)

### Comments  
Text can be commented out using `#`.
