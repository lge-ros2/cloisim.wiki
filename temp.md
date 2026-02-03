commit cab7335fd1f816e6631c7131fb5bb1916f3916bd
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Tue Feb 3 09:43:15 2026 +0900

    Avoid creating root ArticulationBody if model has no child ArticulationBody

commit c6233271b785bc6c27dd55b55b58265c249e9975
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Fri Jan 30 13:25:59 2026 +0900

    feat(core): track plugin startup and expose progress during model/world load
    
    - Add IsStarted flag and Started event to CLOiSimPlugin
    - Convert plugin OnStart() to IEnumerator across plugins for coroutine-based startup
    - Defer _thread.Start() until OnStart coroutine finishes (finally block) to guarantee readiness
    - Introduce PluginStartTracker to aggregate plugin startup state under a model root
      - emits ProgressChanged(started/total) and AllStartedEvent
      - skips subscription for plugins already started
    - Update Main LoadModel/LoadWorld to bind tracker, display startup progress, and wait until all plugins started
    - Normalize SDF import coroutine early exits to 'yield return null' instead of 'yield break'
    
    This enables reliable "all plugins started" signaling and user-visible progress feedback during loading.

commit 85b15ca18a6f365e0a7be66081a7d23030387949
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Thu Jan 29 18:18:24 2026 +0900

    remove RootWorld variable in SDF.Import.Util

commit eded779470c2de4277563d602cb263afaa25bff1
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Wed Jan 28 18:37:42 2026 +0900

    make it background thread for CLOiSimPluginThread

commit f95d273ca9448bcb68f595ae7d94ad6551f72962
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Wed Jan 28 18:33:10 2026 +0900

    Spread calling CLOiSimPlugin::OnStart()

commit 526e3f1ea62feee5bab74bf154f08a2b2387969e
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Wed Jan 28 18:27:02 2026 +0900

    modify sleepThreshold for root articulation body in SDF.Import.Model
    :0 -> 0.01
    
    move creation of root articulation body into AfterImportModel()
    

commit bddfe092c78a640756dcab770c9ba2e903e0c453
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Fri Jan 23 17:36:50 2026 +0900

    Fix lidar visualization not rendering by updating URP layer filtering
    - Add "Visualization" layer for lidar LineRenderer visualization
    - Include Visualization in URP renderer Opaque/Transparent layer masks and main camera culling mask
    - Keep sensor/lidar cameras limited to Default+Plane to prevent sensor capture
    - Move lidar LineRenderer to dedicated child object (__laser_visualizer__)
    - Use default volumeLayerMask instead of GetMask("Nothing")

commit 9d3f32947e2c74dfa45a8d5e5a4ca7ee897e9073
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Fri Jan 23 15:56:17 2026 +0900

    fix(sdf-import): smooth SDF load by pausing physics and yielding import loops
    - coroutine-based import, defer joints/plugins, stabilize physics
      - Convert ImportModel to IEnumerator; propagate coroutine import pipeline
    - Pause physics simulation during world/model import and restore after SyncTransforms.
    - Yield per imported model/actor to reduce frame spikes.
    - Defer joint creation until all links/models are loaded (StoreJoints → ImportJoint)
    - Defer plugin creation until after joints (StorePlugins → ImportPlugin)
    - Main: wrap load with SimulationMode.Script → SyncTransforms → FixedUpdate
    - Main: use onCreatedRoot object; SetModelForDeploy(target.transform); extract TrackModel()
    - Add onCreatedRoot callback; Start(model) now yields and returns root via callback
    - Remove temporary SetActive(false/true) around plugin add to avoid flicker


commit 20f62306a5e73f1db81c9092b2c2e30a9b29558d
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Fri Jan 23 13:20:57 2026 +0900

    fix(thread): replace Join/Abort shutdown with RequestStop + TryJoinStep
    - CLOiSimPluginThread: non-blocking stop request and join polling
    - CLOiSimPlugin: async OnDestroy awaits thread shutdown completion
    - Remove Thread.Abort in MultiCamera
    - Reduce shutdown log spam (UNITY_EDITOR only)

commit eb0da0f8fdbbe05dbf2b163ac9b64548ad9a16c2
Author: Hyunseok Yang <hyunseok7.yang@lge.com>
Date:   Wed Jan 21 18:20:22 2026 +0900

    Modify CLOiSimPlugin Base class
    - remove attached Device list
    
    Modify RealSensePlugin
    - add ConfigureDepthScaleFromParameters() function after find cameras
    
    Modify Device base class
    - trigger handling functions of starting in DelayedStart()
