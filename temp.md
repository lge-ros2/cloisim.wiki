```
private void SetupLaserCamera()
{
    // --- 1) 기본 HFOV/VFOV 결정(초기값) ---
    // 기존 코드의 의도를 유지: 3D(멀티레이)일 때 HFOV_FOR_3D_LIDAR, 2D일 때 HFOV_FOR_2D_LIDAR
    LaserCameraHFov = (vertical.samples > 1) ? HFOV_FOR_3D_LIDAR : HFOV_FOR_2D_LIDAR;
    LaserCameraHFovHalf = LaserCameraHFov * 0.5f;

    // 안전하게 vertical 초기값 설정 (vertical.samples == 1이면 angle.range가 0일 수 있음)
    if (vertical.samples > 1)
    {
        LaserCameraVFov = Mathf.Max(0.0001f, vertical.angle.range); // degree
    }
    else
    {
        // single-line LIDAR: vertical 해상도(각도)만큼 최소 VFOV를 잡음
        // vertical.angleStep 혹은 laserAngleResolution.V 사용
        float fallbackVStep = (laserAngleResolution != null && laserAngleResolution.V > 0f) ? laserAngleResolution.V : (float)vertical.angleStep;
        LaserCameraVFov = Mathf.Max(0.1f, fallbackVStep);
    }
    var LaserCameraVFovHalf = LaserCameraVFov * 0.5f;

    // --- 2) 안전한 angle resolution 확보 (deg 단위) ---
    float angleResH = (laserAngleResolution != null && laserAngleResolution.H > 0f) ? laserAngleResolution.H : (float)horizontal.angleStep;
    float angleResV = (laserAngleResolution != null && laserAngleResolution.V > 0f) ? laserAngleResolution.V : (float)vertical.angleStep;

    // 방어코드: 0 체크
    if (angleResH <= 0f) angleResH = 0.1f;
    if (angleResV <= 0f) angleResV = 0.1f;

    // --- 3) 동적 해상도 꺼서 픽셀↔각도 매핑 고정 ---
    RTHandles.SetHardwareDynamicResolutionState(false);

    // --- 4) 렌더 텍스처 크기 계산 (픽셀 수 = FOV / angleResolution) ---
    // 주의: CeilToInt을 사용해 최소 1픽셀 보장
    var renderTextrueWidth = Mathf.Max(1, Mathf.CeilToInt(LaserCameraHFov / angleResH));
    var renderTextrueHeight = Mathf.Max(1, Mathf.CeilToInt(LaserCameraVFov / angleResV));

    // --- 5) RT 재할당(기존 있으면 해제) ---
    _rtHandle?.Release();
    _rtHandle = RTHandles.Alloc(
        width: renderTextrueWidth,
        height: renderTextrueHeight,
        slices: 1,
        depthBufferBits: DepthBits.None,
        colorFormat: GraphicsFormat.R8G8B8A8_UNorm,
        filterMode: FilterMode.Point,
        wrapMode: TextureWrapMode.Clamp,
        dimension: TextureDimension.Tex2D,
        msaaSamples: MSAASamples.None,
        enableRandomWrite: false,
        useMipMap: false,
        autoGenerateMips: false,
        isShadowMap: false,
        anisoLevel: 0,
        mipMapBias: 0,
        bindTextureMS: false,
        useDynamicScale: false, // 반드시 false
        memoryless: RenderTextureMemoryless.None,
        name: "LidarDepthTexture");

    laserCam.targetTexture = _rtHandle.rt;

    // --- 6) "실제" HFOV/VFOV 재계산 (픽셀 단위에 맞춘 실제 각 범위) ---
    // 이 값들을 projection에 사용하면 픽셀->각도 매핑이 정확해짐
    var actualHFOV = renderTextrueWidth * angleResH; // degree
    var actualVFOV = renderTextrueHeight * angleResV; // degree

    // 업데이트(필드에 반영)
    LaserCameraHFov = actualHFOV;
    LaserCameraHFovHalf = LaserCameraHFov * 0.5f;
    LaserCameraVFov = actualVFOV;
    LaserCameraVFovHalf = LaserCameraVFov * 0.5f;

    // --- 7) projection matrix 설정 ---
    // SensorHelper.MakeProjectionMatrixPerspective이 degree를 기대한다고 가정
    var projMatrix = SensorHelper.MakeProjectionMatrixPerspective(LaserCameraHFov, LaserCameraVFov, laserCam.nearClipPlane, laserCam.farClipPlane);
    laserCam.ResetWorldToCameraMatrix();
    laserCam.ResetProjectionMatrix();
    laserCam.projectionMatrix = projMatrix;

    // --- 8) 카메라 성능/렌더 세팅 (원래대로) ---
    laserCam.allowHDR = true;
    laserCam.allowMSAA = false;
    laserCam.allowDynamicResolution = false;
    laserCam.useOcclusionCulling = true;

    laserCam.stereoTargetEye = StereoTargetEyeMask.None;

    laserCam.orthographic = false;
    laserCam.nearClipPlane = scanRange.min;
    laserCam.farClipPlane = scanRange.max;
    laserCam.cullingMask = LayerMask.GetMask("Default") | LayerMask.GetMask("Plane");

    laserCam.clearFlags = CameraClearFlags.Nothing;
    laserCam.depthTextureMode = DepthTextureMode.Depth;

    laserCam.renderingPath = RenderingPath.DeferredShading;

    var universalLaserCamData = laserCam.GetUniversalAdditionalCameraData();
    universalLaserCamData.renderShadows = false;
    universalLaserCamData.stopNaN = true;
    universalLaserCamData.dithering = true;
    universalLaserCamData.allowXRRendering = false;
    universalLaserCamData.volumeLayerMask = LayerMask.GetMask("Nothing");
    universalLaserCamData.renderType = CameraRenderType.Base;
    universalLaserCamData.requiresColorOption = CameraOverrideOption.Off;
    universalLaserCamData.requiresDepthOption = CameraOverrideOption.Off;
    universalLaserCamData.requiresColorTexture = false;
    universalLaserCamData.requiresDepthTexture = true;
    universalLaserCamData.cameraStack.Clear();

    var depthShader = Shader.Find("Sensor/Depth");
    depthMaterial = new Material(depthShader);
    depthMaterial.SetInt("_FlipX", 1); // Store CCW direction for ROS2 sensor data

    var cb = new CommandBuffer();
    var tempTextureId = Shader.PropertyToID("_RenderCameraDepthTexture");
    cb.GetTemporaryRT(tempTextureId, -1, -1);
    cb.Blit(BuiltinRenderTextureType.CameraTarget, tempTextureId);
    cb.Blit(tempTextureId, BuiltinRenderTextureType.CameraTarget, depthMaterial);
    laserCam.AddCommandBuffer(CameraEvent.AfterEverything, cb);

    cb.ReleaseTemporaryRT(tempTextureId);
    cb.Release();

    laserCam.enabled = false;

    if (_noise != null)
    {
        _noise.SetClampMin(scanRange.min);
        _noise.SetClampMax(scanRange.max);
    }

    // --- 9) 디버그 출력(런타임 검증용) ---
    Debug.LogFormat("[Lidar.SetupLaserCamera] render size: {0} x {1} (w x h)", renderTextrueWidth, renderTextrueHeight);
    Debug.LogFormat("[Lidar.SetupLaserCamera] angleRes: H={0}deg, V={1}deg", angleResH, angleResV);
    Debug.LogFormat("[Lidar.SetupLaserCamera] actualFOV: HFOV={0}deg, VFOV={1}deg", LaserCameraHFov, LaserCameraVFov);
    Debug.LogFormat("[Lidar.SetupLaserCamera] projection aspect (w/h) = {0:F4}", (float)renderTextrueWidth / (float)renderTextrueHeight);
}

```