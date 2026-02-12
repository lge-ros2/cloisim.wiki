// VCSEL_IR.compute
// Generate IR (grayscale) from depth using a VCSEL dot mask + distance falloff.
// - Input : StructuredBuffer<float> _Input        (depth per pixel, meters)
// - Output: RWByteAddressBuffer _Output           (1 byte per pixel used: L8)
// - Mask  : Texture2D<float> _VcselMask          (R8/L8 grayscale pattern)
//
// Notes:
// * Designed to minimize C# side changes: the kernel name is CS_VCSEL_IR,
//   and parameters follow the same naming style as your existing compute.
// * Only the first byte of each 4-byte pixel slot is used (L8).
// * Depth-based falloff: I = mask * _IR_Intensity / d^_IR_FalloffK
// * Optional: replication (tiling), horizontal flip, simple blur, small noise.
//
// Thread group size: 8x8 is conservative & friendly to most GPUs.

#pragma kernel CS_VCSEL_IR

// ---------------------------
// Common params (kept aligned with your existing shader style)
// ---------------------------
cbuffer Params : register(b0)
{
    float  _DepthMax;       // not strictly required here, kept for consistency
    float  _DepthScale;     // not strictly required here, kept for consistency
    int    _Width;
    int    _Height;
    int    _UnitSize;       // set to 1 (L8) in ToF mode

    // ---- IR/VCSEL specific ----
    float  _FovH;           // (optional) radians; not used in this screen-space mapping
    float  _FovV;           // (optional) radians; not used in this screen-space mapping
    int    _Replication;    // tiling count (>=1). e.g., 1 = no tile, 5 = 5x repeat
    float  _IR_Intensity;   // base intensity scale
    float  _IR_FalloffK;    // 1 / d^k falloff (k >= 0)
    float  _NoiseStd;       // small additive noise amplitude (0..~0.1)
    float  _SpotSigmaPx;    // ~0: off, >0: small 3x3 blur around spot (in mask texel units)
    int    _FloodMode;      // >0: ignore mask, treat mask = 1
    int    _FlipX;          // >0: horizontal flip of UV (for convenience)
    int2   _MaskSize;       // mask texture size (w,h)
}

// ---------------------------
// Resources
// ---------------------------

// Input depth buffer (float per pixel)
StructuredBuffer<float>  _Input     : register(t0);

// VCSEL mask (grayscale). Import as R8/L8 (Linear, no sRGB, no mipmaps).
Texture2D<float>         _VcselMask : register(t1);

// Output byte-address buffer (4 bytes per pixel; we only use byte[0] as L8)
RWByteAddressBuffer      _Output    : register(u0);

// Samplers
SamplerState samplerLinearRepeat
{
    Filter   = MIN_MAG_MIP_LINEAR;
    AddressU = Wrap;
    AddressV = Wrap;
};

SamplerState samplerLinearClamp
{
    Filter   = MIN_MAG_MIP_LINEAR;
    AddressU = Clamp;
    AddressV = Clamp;
};

// ---------------------------
// Utilities
// ---------------------------

float hash11(uint n)
{
    // Very small, fast hash -> [0,1)
    n = (n << 13u) ^ n;
    uint nn = (n * (n * n * 15731u + 789221u) + 1376312589u);
    return (nn & 0x00FFFFFFu) / 16777215.0; // 24-bit mantissa
}

float sampleMask(float2 uv)
{
    // Optional replication (tiling)
    int rep = max(_Replication, 1);
    uv *= (float)rep;
    uv = frac(uv); // 0..1

    // Optional simple 3x3 blur (when _SpotSigmaPx > 0)
    if (_SpotSigmaPx > 0.01 && _MaskSize.x > 0 && _MaskSize.y > 0)
    {
        float2 texel = 1.0 / float2(_MaskSize);
        float s = 0.0;
        float wsum = 0.0;

        // 3x3 approximate Gaussian kernel (1 2 1; 2 4 2; 1 2 1), scaled by sigma
        static const float k[9] = {1,2,1, 2,4,2, 1,2,1};
        [unroll]
        for (int j = -1; j <= 1; ++j)
        {
            [unroll]
            for (int i = -1; i <= 1; ++i)
            {
                float ww = k[(j+1)*3 + (i+1)];
                float2 uv2 = uv + float2(i, j) * texel * _SpotSigmaPx;
                uv2 = frac(uv2);
                s += _VcselMask.SampleLevel(samplerLinearRepeat, uv2, 0).r * ww;
                wsum += ww;
            }
        }
        return (wsum > 0.0) ? (s / wsum) : 0.0;
    }
    else
    {
        return _VcselMask.SampleLevel(samplerLinearRepeat, uv, 0).r;
    }
}

// ---------------------------
// Kernel
// ---------------------------

[numthreads(8, 8, 1)]
void CS_VCSEL_IR(uint3 id : SV_DispatchThreadID)
{
    if (id.x >= (uint)_Width || id.y >= (uint)_Height) return;

    const uint idx = id.y * (uint)_Width + id.x;

    // 1) Depth (meters). Guard zero/negative.
    float d = _Input[idx];
    d = max(d, 1e-4);

    // 2) Screen-space UV (0..1). Flip if requested.
    float2 uv = float2((id.x + 0.5) / (float)_Width,
                       (id.y + 0.5) / (float)_Height);
    if (_FlipX > 0) uv.x = 1.0 - uv.x;

    // 3) Mask sampling (or flood)
    float m = (_FloodMode > 0) ? 1.0 : sampleMask(uv);

    // 4) Distance falloff: I = m * I0 / d^k
    float I = m * _IR_Intensity / pow(d, max(_IR_FalloffK, 0.0));

    // 5) Tiny noise (optional)
    if (_NoiseStd > 0.0001)
    {
        uint h = idx ^ (uint)(_Width * _Height);
        float n = (hash11(h) * 2.0 - 1.0) * _NoiseStd; // [-NoiseStd, +NoiseStd]
        I += n;
    }

    // 6) Quantize to L8
    I = saturate(I);
    uint v = (uint)round(I * 255.0);

    // 7) Store to the first byte of the 4-byte pixel slot
    const uint baseAddr = idx * 4;
    _Output.Store(baseAddr + 0, v);
    _Output.Store(baseAddr + 1, 0);
    _Output.Store(baseAddr + 2, 0);
    _Output.Store(baseAddr + 3, 0);
}
