# Roadmap

## Current: v0.9.3

The Go floor is 1.27: Go 1.25 is out of support since 1.27 shipped, and one supported version keeps the CI matrix honest.

## Next (before v1.0)

- Features for capabilities that need their own API first: binding arrays, 16-bit norm formats, multiview, dual-source blending, texture atomics, mesh shaders
- `Features` width and shape settled before the v1.0 freeze

## Released

### v0.9.3 (2026-12-14)
- Go floor raised to 1.27: go.mod, one supported version in CI with `GOTOOLCHAIN: local`, README and CONTRIBUTING requirements

### v0.9.2 (2026-11-22)
- `AdapterIdentity`: `DeviceUUID`, `PCIBusID`, `AdapterLUID` and `MetalRegistryID` next to `AdapterInfo`, with per-identifier lifetime promises

### v0.9.1 (2026-11-15)
- `DefaultInstanceDescriptor().Backends` is `BackendsAll`: the hardware backends, GL included; software stays explicit-only

### v0.9.0 (2026-11-15)
- `BackendSoftware = 6` and `BackendsSoftware = 1 << 6 = 64`: the Pure Go software renderer in the backend set, outside `BackendsAll` (selected explicitly)
- `Backends` is a `uint32` as Rust wgpu-types' is; the `Backend` constants are explicit values, so an added constant can no longer renumber the existing ones
- A drift test pins `BackendsX == 1 << BackendX` for all six pairs, so `Contains` can never disagree with a flag

### v0.8.2 (2026-11-02)
- `TextureFormat` helpers ported from Rust wgpu-types: `BlockDimensions`, `IsCompressed`, `BlockCopySizeAspect`, `SampleType`, `Components`, `ComponentsWithAspect`, `RemoveSrgbSuffix`, `AddSrgbSuffix`
- A table test covers every format and fails when a format has no row

### v0.8.1 (2026-11-02)
- 12 shader capability features (bits 25-36): PrimitiveIndex, ClipDistances, ShaderEarlyDepthTest, ShaderInt64, ShaderInt64AtomicMinMax, ShaderInt64AtomicAllOps, ShaderFloat32Atomic, ShaderI16, ShaderBarycentrics, ShaderPerVertex, SubgroupVertex, ShaderDrawIndex
- Feature names come from a table keyed by the constants; a test fails on a member without a name

### v0.8.0 (2026-08-31)
- Viewport (6 float32) — maps 1:1 to VkViewport/MTLViewport/D3D12_VIEWPORT
- ScissorRect (4 uint32) — maps 1:1 to MTLScissorRect/VkRect2D
- DrawArgs (4 uint32) — byte-identical to VkDrawIndirectCommand
- DrawIndexedArgs (5 fields, int32 BaseVertex) — byte-identical to VkDrawIndexedIndirectCommand
- Layout verification tests (unsafe.Sizeof/Offsetof)

### v0.7.0 (2026-08-30)
- `DownlevelFlags` (27 constants, explicit `1 << N` bit positions matching Rust wgpu-types)
- `DownlevelCapabilities` struct (Flags, Limits, ShaderModel — 3 fields)
- `DownlevelLimits` (reserved), `ShaderModel` named type (Sm2/Sm4/Sm5)
- `DefaultDownlevelCapabilities()`, `IsWebGPUCompliant()`, `DownlevelFlagsCompliant()`
- `DownlevelLimits()` renamed to `DownlevelDefaultLimits()`
- 379 LOC tests

### v0.6.0 (2026-08-27)
- Ray tracing: `AccelerationStructureFlags`, `BlasTriangleGeometrySizeDescriptor`, `CreateBlasDescriptor`, `CreateTlasDescriptor`, `AccelerationStructureBindingLayout`
- 5 feature bits (20-24): RayQuery, RayHitVertexReturn, ExtendedASVertexFormats, ASBindingArray, RayTracingPipelines
- 4 buffer usage bits (11-14): AccelerationStructureScratch, BlasInput, TlasInput, AccelerationStructureQuery
- 8 limits fields for RT hardware capabilities
- Tests for bit positions, no-overlap, flags Contains()

### v0.5.2 (2026-08-11)
- `Features.Contains()` fix — all-bits containment semantics

### v0.5.1 (2026-06-28)
- `TextureFormat.BlockCopySize()` — canonical bytes-per-texel-block

### v0.5.0 (2026-04-21)
- **BREAKING:** PrimitiveTopology, FrontFace, CullMode renumbered — zero value = WebGPU spec default
- Removed `*Undefined` sentinel constants
- `DefaultPrimitiveState()` now returns `PrimitiveState{}` (zero value)

### v0.4.0 (2026-04-03)
- `BlendComponent.UsesConstant()` for blend constant validation

### v0.3.0 (2026-03-10)
- `TextureUsage.ContainsUnknownBits()` for validation

### v0.2.0 (2026-01-29)
- webgpu.h spec-compliant enum values
- Binary compatibility with wgpu-native

### v0.1.0 (2026-01-29)
- Initial release with core WebGPU types

## Planned

### v1.0.0
- Stable API matching WebGPU spec
- Full coverage of all WebGPU types
- Comprehensive documentation

## Design Principles

1. **Zero dependencies** — Always
2. **WebGPU spec compliance** — Follow W3C WebGPU exactly
3. **Go-idiomatic zero values** — Zero value of any type should be the spec default
4. **Ecosystem compatibility** — Works with all gogpu projects
