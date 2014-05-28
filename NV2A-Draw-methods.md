All of these are between NV097_SET_BEGIN_END with BEGIN(primitive type) and END

### Inline Buffer / SetVertexData [GL style BEGIN / END xbox rendering]

* Format set by setter functions? What if the format changes halfway through?
* Set data using either NV097_SET_VERTEX4F, NV097_SET_NORMAL3F, ... or NV097_SET_VERTEX_DATA*
* Next vertex selected using NV097_SET_VERTEX4F and probably [but not confirmed] NV097_SET_VERTEX* in general

### Inline Array  / DrawPrimitiveUP / DrawIndexedPrimitiveUP

* Not indexed, duplicate vertices will be reuploaded
* NV097_INLINE_ARRAY
* Uses attribute format from NV097_SET_VERTEX_DATA_ARRAY_FORMAT, also accepts stride = 0

### Inline Elements / DrawIndexedPrimitive

* Uses attribute format from NV097_SET_VERTEX_DATA_ARRAY_FORMAT
* Indexed, index uploads using NV097_ARRAY_ELEMENT16, NV097_ARRAY_ELEMENT32

### Draw Arrays / DrawPrimitive

* Uses vertex buffer from NV097_SET_VERTEX_DATA_ARRAY_OFFSET
* Uses attribute format from NV097_SET_VERTEX_DATA_ARRAY_FORMAT
* Maximum of 256 vertices per draw call
* Maximum number of addressable vertices 0xffff (index_of_first_vertex <= 0xffff; (index_of_first_vertex + vertex_count) <= 0xffff)
* 2 Arguments: Number of vertices, Index of first Vertex