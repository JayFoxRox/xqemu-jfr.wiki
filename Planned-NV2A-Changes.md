# Cleanup

* Use conversion functions for vertex attributes and pixel formats using callbacks
* Comments in the pixel shader generator
* Remove model export from emulator or at least to a seperate file
* Move transform feedback elsewhere?
* Remove KelvinState
  * Use PGRAPH registers instead of new variables
* Move registers and methods to a new file
  * Should be dumped from a game with debug symbols
  * Get rid of the 0x0097#### crap and use 0x005c#### again..

# Resource system / Caching

Cached and dirty objects

* Textures
  * Generation of GL Texture Object
* Transform program + Fixed Function Pipeline
  * Compiled to GL Vertex Shader Object
* Combiner state
  * Compiled to GL Fragment Shader Object
* Pipeline path
  * Combination of Vertex Shader and Fragment Shader
  * Compiled to GL Program Object
* Pipeline settings
  * Alpha state:
  * Texture state:
  * Matrix state:
  * Depth state:
  * Stencil state:

To be decided:

* Zeta/Color Surface
  * Generation of Renderbuffer Objects
  * If OpenGL supports multiple FBOs per renderbuffer we can generate a Framebuffer Object per Renderbuffer combination
  * To be decided:
    1. Don't cache and create a hardcoded list for each Color / Z / Stencil format?
    1. Just create a surface with highest precission and resize buffers on up- / download?
    1. Create one Renderbuffer per format with the maxmimum size instead of hundreds of multiple size?
      * Would there be any performance differences?

## Program flow

### Resource activation (WIP)

#### nv2a_gpu_resource.h?

    typedef struct {
        ??? hashtable;
        void(*init)(PGRAPHState* pg, void* instance, void* opaque); // Creates a resource, opaque from find_or_init_resource
        bool(*is_dirty)(PGRAPHState* pg, void* instance); // Checks wether the resource is dirty / unusable
        bool(*activate)(PGRAPHState* pg, void* instance, void* opaque); // Activates resource, opaque from activate_resouce
        void(*destroy)(PGRAPHState* pg, void* instance); // Destroys a resource
        size_t instance_size; // Size we need for variables (such as GL object handles)
    } NV2AResourceHandler;

    typedef struct {
        NV2AResourceHandler* handler;
        uint8_t instance_data[];
    } NV2AResource;

    //NV2ATextureResource is of base type NV2A_UMAResource
    typedef struct {
       NV2A_UMAResource
    }

    bool uma_resource_is_dirty(PGRAPHState* pg, NV2A_UMAResource* r) {
        return memory_is_dirty(r->addr,r->size,DIRTY_MEMORY_NV2A_GPU_RESOURCES);
    }

    bool vertex_shader_is_dirty(PGRAPHState* pg, NV2AVertexShaderResource* r) {
        return pg->vertex_shader_dirty;
    }

   void vertex_shader_reset_dirty() {
   }

#### nv2a_gpu_resource.c

    // This is KISS. Another strategy would be to dirty resources whenever the first resource sharing the same space is updated.
    void find_dirty_resources(void) {
        for (each object in c) {
            r->dirty |= r->is_dirty(pg, r);
        }        
    }

    NV2AResource* activate_resource(PGRAPHState* pg, NV2AResourceHandler* rh, void* opaque) {
        find_resource();
        if (r->dirty) {
            r->update(pg, r, opaque);
            return;
        }
        r->dirty = false;
    }

#### nv2a_gpu.c:

    void set_gl_texture(PGRAPHState* pg, unsigned int slot) {
        NV2ATextureResource* r = activate_resource(pg, texture_cache_handler, &slot);
    }

##### renderer
   
    ...

    find_dirty_resources();
    set_gl_surfaces(pg);
    set_gl_alpha_state(pg);
    set_gl_depth_state(pg);
    ...
    GLint vs = set_gl_vertex_shader(pg);
    pg->resources.vertex_shader_dirty = false;
    GLint fs = set_gl_fragment_shader(pg);
    set_gl_program(vs,fs);
    for(i = 0; i < NV2A_GPU_TEXTURE_UNITS; i++) {
        set_gl_texture(pg, i);
    } 

    /* Do the actual draw call */
    if (array) {
        set_gl_attributes_array();
        draw();
    } else if (buffer) {
        set_gl_attributes_buffer();
        draw();
    } else if (elements) {
        set_gl_attributes_elements();
        draw_indexed();
    }
    
    /* We just checked and updated all resources, we must be clean */
    mark_clean(DIRTY_MEMORY_NV2A_GPU_RESOURCES);
    ...

##### puller

    while(1) {
        ...
        case METHOD: state->value = parameter; state->dirty = 1; break;
        ...
    }