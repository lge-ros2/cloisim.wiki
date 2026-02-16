// VCSEL_IR_Stencil.compute
// Depth 기반 밝기를 VCSEL 패턴 도트 위치에만 출력하는 스텐실형 IR 생성기

#pragma kernel CS_VCSEL_IR

cbuffer Params : register(b0)
{
    float  _DepthMax;       // depth 정규화용 (meters)
    float  _DepthScale;     // 사용 안 하지만 구조 유지
    int    _Width;
    int    _Height;
    int    _UnitSize;       // 1 (L8)

    float  _MaskThreshold;  // 도트 판정 임계값 (예: 0.5 ~ 0.8)
    float  _IR_Intensity;   // 전체 밝기 스케일 (1.0 권장)
    int    _Replication;    // 패턴 반복 수 (>=1)
    int    _FlipX;          // 수평 반전
    int2   _MaskSize;       // 마스크 텍스처 크기
}

// ---------------- Resources ----------------

StructuredBuffer<float>  _Input     : register(t0);
Texture2D<float>         _VcselMask : register(t1);
RWByteAddressBuffer      _Output    : register(u0);

SamplerState samplerLinearRepeat
{
    Filter   = MIN_MAG_MIP_LINEAR;
    AddressU = Wrap;
    AddressV = Wrap;
};

// ---------------- Kernel ----------------

[numthreads(8, 8, 1)]
void CS_VCSEL_IR(uint3 id : SV_DispatchThreadID)
{
    if (id.x >= (uint)_Width || id.y >= (uint)_Height) return;

    uint idx = id.y * (uint)_Width + id.x;

    // 1️⃣ Depth 읽기
    float d = _Input[idx];
    d = max(d, 0.0);

    // 2️⃣ Depth → 0~1 밝기 변환 (가까울수록 밝게)
    float depthGray = 1.0 - saturate(d / _DepthMax);

    // 3️⃣ UV 계산
    float2 uv = float2((id.x + 0.5) / (float)_Width,
                       (id.y + 0.5) / (float)_Height);

    if (_FlipX > 0)
        uv.x = 1.0 - uv.x;

    // 4️⃣ 패턴 반복
    int rep = max(_Replication, 1);
    uv *= (float)rep;
    uv = frac(uv);

    // 5️⃣ 마스크 샘플
    float m = _VcselMask.SampleLevel(samplerLinearRepeat, uv, 0).r;

    // 6️⃣ 스텐실 처리 (도트 위치만 1)
    float dotMask = step(_MaskThreshold, m);

    // 7️⃣ 최종 밝기
    float I = depthGray * dotMask * _IR_Intensity;

    // 8️⃣ 8bit 변환
    I = saturate(I);
    uint v = (uint)round(I * 255.0);

    // 9️⃣ L8 저장
    uint baseAddr = idx * 4;
    _Output.Store(baseAddr + 0, v);
    _Output.Store(baseAddr + 1, 0);
    _Output.Store(baseAddr + 2, 0);
    _Output.Store(baseAddr + 3, 0);
}
