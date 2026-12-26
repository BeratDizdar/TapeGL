package TapeGL

import gl "vendor:OpenGL"

m_GlobalVAO: u32
m_BufferTape: struct {
	type: []u32,
	handle: []u32,
	usage: []u32,
	index: int,
}
m_TextureTape: struct {
	type: []u32,
	handle: []u32,
	index: int,
}
m_ShaderTape: struct {
	handle: []u32,
	index:  int,
}

bufferTapeAllocate :: proc(count: i32) {
	m_BufferTape.handle = make([]u32, count)
	m_BufferTape.type = make([]u32, count)
	m_BufferTape.usage = make([]u32, count)
	m_BufferTape.index = 0

	gl.GenBuffers(count, raw_data(m_BufferTape.handle))
}

bufferTapeFree :: proc() {
	if len(m_BufferTape.handle) == 0 do return
	gl.DeleteBuffers(i32(len(m_BufferTape.handle)), raw_data(m_BufferTape.handle))

	delete(m_BufferTape.handle)
	delete(m_BufferTape.type)
	delete(m_BufferTape.usage)
	m_BufferTape.handle = nil
	m_BufferTape.type = nil
	m_BufferTape.usage = nil
	m_BufferTape.index = 0
}

bufferTapeNext :: proc() {
	m_BufferTape.index = (m_BufferTape.index + 1) % len(m_BufferTape.handle)
}

bufferTapePrev :: proc() {
	n := len(m_BufferTape.handle)
	m_BufferTape.index = (m_BufferTape.index - 1 + n) % n
}

bufferUsageStatic :: proc() {
	m_BufferTape.usage[m_BufferTape.index] = gl.STATIC_DRAW
}

bufferUsageDynamic :: proc() {
	m_BufferTape.usage[m_BufferTape.index] = gl.DYNAMIC_DRAW
}

bufferUsageStream :: proc() {
	m_BufferTape.usage[m_BufferTape.index] = gl.STREAM_DRAW
}

bufferMakeTextureBuffer :: proc(data: []$T) {
	index := m_BufferTape.index
	type:u32 = gl.TEXTURE_BUFFER
	m_BufferTape.type[index] = type

	gl.BindBuffer(type, m_BufferTape.handle[index])
	gl.BufferData(type, len(data) * size_of(T), raw_data(data), m_BufferTape.usage[m_BufferTape.index])
}

textureTapeAllocate :: proc(count: i32) {
	m_TextureTape.handle = make([]u32, count)
	m_TextureTape.type = make([]u32, count)
	m_TextureTape.index = 0

	gl.GenTextures(count, raw_data(m_TextureTape.handle))
}

textureTapeFree :: proc() {
	if len(m_TextureTape.handle) == 0 do return
	gl.DeleteTextures(i32(len(m_TextureTape.handle)), raw_data(m_TextureTape.handle))

	delete(m_TextureTape.handle)
	delete(m_TextureTape.type)
	m_TextureTape.handle = nil
	m_TextureTape.type = nil
	m_TextureTape.index = 0
}

textureTapeNext :: proc() {
	m_TextureTape.index = (m_TextureTape.index + 1) % len(m_TextureTape.handle)
}

textureTapePrev :: proc() {
	n := len(m_TextureTape.handle)
	m_TextureTape.index = (m_TextureTape.index - 1 + n) % n
}

textureAttachBuffer :: proc() {
	tex_idx := m_TextureTape.index
	buf_idx := m_BufferTape.index

	m_TextureTape.type[tex_idx] = gl.TEXTURE_BUFFER
	gl.BindTexture(gl.TEXTURE_BUFFER, m_TextureTape.handle[tex_idx])
	gl.TexBuffer(gl.TEXTURE_BUFFER, gl.RG32F, m_BufferTape.handle[buf_idx])
}

textureBind :: proc(unit: u32) {
	i := m_TextureTape.index
	gl.ActiveTexture(gl.TEXTURE0 + unit)
	gl.BindTexture(m_TextureTape.type[i], m_TextureTape.handle[i])
}

shaderTapeAllocate :: proc(count: i32) {
	m_ShaderTape.handle = make([]u32, count)
	m_ShaderTape.index = 0
}

shaderTapeFree :: proc() {
	if len(m_ShaderTape.handle) == 0 do return
	for h in m_ShaderTape.handle {
		gl.DeleteProgram(h)
	}

	delete(m_ShaderTape.handle)
	m_ShaderTape.handle = nil
	m_ShaderTape.index = 0
}

shaderTapeNext :: proc() {
	m_ShaderTape.index = (m_ShaderTape.index + 1) % len(m_ShaderTape.handle)
}

shaderTapePrev :: proc() {
	n := len(m_ShaderTape.handle)
	m_ShaderTape.index = (m_ShaderTape.index - 1 + n) % n
}

shaderMake :: proc(vert_src, frag_src: string) {
	i := m_ShaderTape.index
	if m_ShaderTape.handle[i] != 0 {
		gl.DeleteProgram(m_ShaderTape.handle[i])
	}

	prog, ok := gl.load_shaders_source(vert_src, frag_src)
	if ok {
		m_ShaderTape.handle[i] = prog
	}
}

shaderMakeIO :: proc(vert_file, frag_file: string) {
	i := m_ShaderTape.index
	if m_ShaderTape.handle[i] != 0 {
		gl.DeleteProgram(m_ShaderTape.handle[i])
	}

	prog, ok := gl.load_shaders_file(vert_file, frag_file)
	if ok {
		m_ShaderTape.handle[i] = prog
	}
}

shaderUse :: proc() {
	gl.UseProgram(m_ShaderTape.handle[m_ShaderTape.index])
}

shaderSamplerBinding :: proc(name: cstring, unit: i32) {
	gl.Uniform1i(gl.GetUniformLocation(m_ShaderTape.handle[m_ShaderTape.index], name), unit)
}

drawArrays :: proc(count: i32) {
	gl.DrawArrays(gl.TRIANGLES, 0, count)
}
