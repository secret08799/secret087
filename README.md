# secret087 name: Build APK

# ALL-IN-ONE: this single file creates the whole Unity project and builds the APK.
# Change the package name on the next line to something of your own (letters and dots only).
env:
  PACKAGE_ID: com.yourname.yourfangame

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Free disk space
        run: |
          sudo rm -rf /usr/share/dotnet /opt/ghc /usr/local/lib/android /opt/hostedtoolcache/CodeQL

      - name: Create the Unity project files
        run: |
          mkdir -p Assets/Scripts Assets/Editor Packages ProjectSettings
          cat > Assets/Scripts/Settings.cs <<'FILE_EOF'
          using System.Collections.Generic;
          using System.IO;
          using UnityEngine;

          // Toggles live in toggles.txt so both the wrist menu and ADB can change them.
          public class Settings : MonoBehaviour {
              static readonly Dictionary<string, bool> vals = new Dictionary<string, bool>();
              static string path;
              float next;

              void Awake() {
                  path = Path.Combine(Application.persistentDataPath, "toggles.txt");
                  Reload();
              }

              public static bool Get(string k) {
                  bool v;
                  return vals.TryGetValue(k, out v) && v;
              }

              public static void Set(string k, bool v) {
                  vals[k] = v;
                  if (path == null) return;
                  var lines = new List<string>();
                  foreach (var kv in vals) lines.Add(kv.Key + "=" + (kv.Value ? 1 : 0));
                  try { File.WriteAllText(path, string.Join("\n", lines.ToArray())); } catch { }
              }

              static void Reload() {
                  try {
                      if (!File.Exists(path)) return;
                      foreach (var line in File.ReadAllLines(path)) {
                          var p = line.Trim().Split('=');
                          if (p.Length == 2) vals[p[0]] = p[1] == "1";
                      }
                  } catch { }
              }

              void Update() {
                  if (Time.time < next) return;
                  next = Time.time + 0.5f;
                  Reload();
              }
          }
          FILE_EOF
          cat > Assets/Scripts/NodePose.cs <<'FILE_EOF'
          using UnityEngine;
          using UnityEngine.XR;

          // Copies a tracked XR device pose onto this transform (local to the player rig).
          public class NodePose : MonoBehaviour {
              public XRNode node;
              InputDevice dev;

              void Update() {
                  if (!dev.isValid) dev = InputDevices.GetDeviceAtXRNode(node);
                  Vector3 p; Quaternion r;
                  if (dev.TryGetFeatureValue(CommonUsages.devicePosition, out p)) transform.localPosition = p;
                  if (dev.TryGetFeatureValue(CommonUsages.deviceRotation, out r)) transform.localRotation = r;
              }
          }
          FILE_EOF
          cat > Assets/Scripts/DevFly.cs <<'FILE_EOF'
          using UnityEngine;
          using UnityEngine.XR;

          // Fly: right trigger = forward (where you look), left trigger = up, either grip = down.
          // When fly is off: normal gravity and left-thumbstick walking.
          public class DevFly : MonoBehaviour {
              public Rigidbody body;
              public Transform head;
              public float forwardSpeed = 9f;
              public float verticalSpeed = 6f;
              public float walkSpeed = 3f;
              public float smoothing = 8f;

              InputDevice left, right;

              void FixedUpdate() {
                  if (!left.isValid) left = InputDevices.GetDeviceAtXRNode(XRNode.LeftHand);
                  if (!right.isValid) right = InputDevices.GetDeviceAtXRNode(XRNode.RightHand);

                  if (!Settings.Get("fly")) {
                      body.useGravity = true;
                      Vector2 stick;
                      left.TryGetFeatureValue(CommonUsages.primary2DAxis, out stick);
                      Vector3 fwd = head.forward; fwd.y = 0; fwd.Normalize();
                      Vector3 rgt = head.right; rgt.y = 0; rgt.Normalize();
                      Vector3 move = (fwd * stick.y + rgt * stick.x) * walkSpeed;
                      body.velocity = new Vector3(move.x, body.velocity.y, move.z);
                      return;
                  }

                  body.useGravity = false;
                  float lt, lg, rt, rg;
                  left.TryGetFeatureValue(CommonUsages.trigger, out lt);
                  left.TryGetFeatureValue(CommonUsages.grip, out lg);
                  right.TryGetFeatureValue(CommonUsages.trigger, out rt);
                  right.TryGetFeatureValue(CommonUsages.grip, out rg);

                  float up = lt - Mathf.Max(lg, rg);
                  Vector3 target = head.forward * (rt * forwardSpeed) + Vector3.up * (up * verticalSpeed);
                  body.velocity = Vector3.Lerp(body.velocity, target, smoothing * Time.fixedDeltaTime);
              }
          }
          FILE_EOF
          cat > Assets/Scripts/LongArms.cs <<'FILE_EOF'
          using UnityEngine;

          public class LongArms : MonoBehaviour {
              public Transform head;
              public Transform leftTracked, rightTracked;  // raw controller poses
              public Transform leftModel, rightModel;      // visible hands
              public float multiplier = 1.5f;

              void LateUpdate() {
                  if (!Settings.Get("longarms")) {
                      Copy(leftTracked, leftModel);
                      Copy(rightTracked, rightModel);
                      return;
                  }
                  Extend(leftTracked, leftModel);
                  Extend(rightTracked, rightModel);
              }

              void Copy(Transform tracked, Transform model) {
                  model.position = tracked.position;
                  model.rotation = tracked.rotation;
              }

              void Extend(Transform tracked, Transform model) {
                  Vector3 offset = tracked.position - head.position;
                  model.position = head.position + offset * multiplier;
                  model.rotation = tracked.rotation;
              }
          }
          FILE_EOF
          cat > Assets/Scripts/WristMenu.cs <<'FILE_EOF'
          using UnityEngine;
          using UnityEngine.XR;

          // A button (right controller) shows/hides the menu next to your left hand.
          public class WristMenu : MonoBehaviour {
              public Transform head, leftWrist;
              public GameObject menuRoot;

              InputDevice right;
              bool lastA;

              void Update() {
                  if (!right.isValid) right = InputDevices.GetDeviceAtXRNode(XRNode.RightHand);
                  bool a;
                  if (right.TryGetFeatureValue(CommonUsages.primaryButton, out a)) {
                      if (a && !lastA) menuRoot.SetActive(!menuRoot.activeSelf);
                      lastA = a;
                  }
              }

              void LateUpdate() {
                  if (!menuRoot.activeSelf) return;
                  Vector3 toHead = (head.position - leftWrist.position).normalized;
                  menuRoot.transform.position = leftWrist.position + Vector3.up * 0.12f + toHead * 0.05f;
                  menuRoot.transform.rotation = Quaternion.LookRotation(menuRoot.transform.position - head.position);
              }
          }
          FILE_EOF
          cat > Assets/Scripts/PokeToggle.cs <<'FILE_EOF'
          using UnityEngine;

          public class Poker : MonoBehaviour { }

          public class PokeToggle : MonoBehaviour {
              public string settingName;
              float cooldown;
              Renderer rend;

              void Awake() { rend = GetComponent<Renderer>(); }

              void Update() {
                  rend.material.color = Settings.Get(settingName)
                      ? new Color(0.2f, 0.8f, 0.3f) : new Color(0.7f, 0.2f, 0.2f);
              }

              void OnTriggerEnter(Collider other) {
                  if (other.GetComponent<Poker>() == null || Time.time < cooldown) return;
                  cooldown = Time.time + 0.4f;
                  Settings.Set(settingName, !Settings.Get(settingName));
              }
          }
          FILE_EOF
          cat > Assets/Scripts/Bootstrap.cs <<'FILE_EOF'
          using UnityEngine;
          using UnityEngine.XR;

          // Builds the whole demo (world, player rig, wrist menu) at runtime so no scene setup is needed.
          public static class Bootstrap {
              [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
              static void Init() {
                  new GameObject("Settings").AddComponent<Settings>();
                  BuildWorld();
                  BuildPlayer();
              }

              static void BuildWorld() {
                  var light = new GameObject("Sun").AddComponent<Light>();
                  light.type = LightType.Directional;
                  light.transform.rotation = Quaternion.Euler(50, -30, 0);

                  var ground = GameObject.CreatePrimitive(PrimitiveType.Cube);
                  ground.transform.position = new Vector3(0, -0.5f, 0);
                  ground.transform.localScale = new Vector3(200, 1, 200);

                  for (int i = 0; i < 12; i++) {
                      var p = GameObject.CreatePrimitive(PrimitiveType.Cube);
                      float a = i * Mathf.PI * 2f / 12f;
                      float h = 2f + (i % 4) * 2f;
                      p.transform.position = new Vector3(Mathf.Cos(a) * 8f, h / 2f, Mathf.Sin(a) * 8f);
                      p.transform.localScale = new Vector3(1.5f, h, 1.5f);
                  }
              }

              static void BuildPlayer() {
                  var root = new GameObject("Player");
                  root.transform.position = new Vector3(0, 0.05f, 0);
                  var rb = root.AddComponent<Rigidbody>();
                  rb.freezeRotation = true;
                  var cap = root.AddComponent<CapsuleCollider>();
                  cap.height = 1.7f; cap.radius = 0.25f; cap.center = new Vector3(0, 0.85f, 0);

                  var head = new GameObject("Head");
                  head.transform.SetParent(root.transform, false);
                  var cam = head.AddComponent<Camera>();
                  cam.tag = "MainCamera";
                  cam.nearClipPlane = 0.05f;
                  cam.clearFlags = CameraClearFlags.SolidColor;
                  cam.backgroundColor = new Color(0.5f, 0.75f, 1f);
                  head.AddComponent<AudioListener>();
                  head.AddComponent<NodePose>().node = XRNode.Head;

                  Transform lt = Tracked("LeftTracked", root.transform, XRNode.LeftHand);
                  Transform rt = Tracked("RightTracked", root.transform, XRNode.RightHand);
                  Transform lm = HandModel("LeftHand", root.transform, false);
                  Transform rm = HandModel("RightHand", root.transform, true);

                  var arms = root.AddComponent<LongArms>();
                  arms.head = head.transform;
                  arms.leftTracked = lt; arms.rightTracked = rt;
                  arms.leftModel = lm; arms.rightModel = rm;

                  var fly = root.AddComponent<DevFly>();
                  fly.body = rb; fly.head = head.transform;

                  var menu = new GameObject("WristMenuRoot");
                  menu.transform.SetParent(root.transform, false);
                  MakeButton(menu.transform, "FLY", "fly", -0.07f);
                  MakeButton(menu.transform, "LONG ARMS", "longarms", 0.07f);
                  menu.SetActive(false);

                  var wm = root.AddComponent<WristMenu>();
                  wm.head = head.transform; wm.leftWrist = lm; wm.menuRoot = menu;
              }

              static Transform Tracked(string name, Transform parent, XRNode node) {
                  var go = new GameObject(name);
                  go.transform.SetParent(parent, false);
                  go.AddComponent<NodePose>().node = node;
                  return go.transform;
              }

              static Transform HandModel(string name, Transform parent, bool poker) {
                  var go = new GameObject(name);
                  go.transform.SetParent(parent, false);
                  var vis = GameObject.CreatePrimitive(PrimitiveType.Sphere);
                  Object.Destroy(vis.GetComponent<Collider>());
                  vis.transform.SetParent(go.transform, false);
                  vis.transform.localScale = Vector3.one * 0.08f;

                  if (poker) {
                      var tip = GameObject.CreatePrimitive(PrimitiveType.Sphere);
                      tip.transform.SetParent(go.transform, false);
                      tip.transform.localPosition = new Vector3(0, 0, 0.07f);
                      tip.transform.localScale = Vector3.one * 0.03f;
                      tip.GetComponent<Collider>().isTrigger = true;
                      var body = tip.AddComponent<Rigidbody>();
                      body.isKinematic = true;
                      tip.AddComponent<Poker>();
                  }
                  return go.transform;
              }

              static void MakeButton(Transform parent, string label, string setting, float x) {
                  var b = GameObject.CreatePrimitive(PrimitiveType.Cube);
                  b.transform.SetParent(parent, false);
                  b.transform.localPosition = new Vector3(x, 0, 0);
                  b.transform.localScale = new Vector3(0.12f, 0.06f, 0.02f);
                  b.GetComponent<Collider>().isTrigger = true;
                  b.AddComponent<PokeToggle>().settingName = setting;

                  var t = new GameObject("Label");
                  t.transform.SetParent(b.transform, false);
                  t.transform.localPosition = new Vector3(0, 0, -0.6f);
                  t.transform.localScale = new Vector3(1f / 0.12f, 1f / 0.06f, 1f / 0.02f);
                  var tm = t.AddComponent<TextMesh>();
                  var font = Resources.GetBuiltinResource<Font>("LegacyRuntime.ttf");
                  tm.font = font;
                  tm.text = label;
                  tm.fontSize = 64;
                  tm.characterSize = 0.0012f;
                  tm.anchor = TextAnchor.MiddleCenter;
                  tm.alignment = TextAlignment.Center;
                  tm.color = Color.white;
                  t.GetComponent<MeshRenderer>().material = font.material;
              }
          }
          FILE_EOF
          cat > Assets/Editor/BuildScript.cs <<'FILE_EOF'
          using System.IO;
          using UnityEditor;
          using UnityEditor.Build;
          using UnityEditor.Build.Reporting;
          using UnityEditor.SceneManagement;
          using UnityEditor.XR.Management;
          using UnityEditor.XR.Management.Metadata;
          using UnityEngine;
          using UnityEngine.XR.Management;

          public static class BuildScript {
              // Change this to your own package name (and update adb/menu.sh to match).
              const string PackageId = "com.yourname.yourfangame";

              public static void Build() {
                  Directory.CreateDirectory("Assets/Scenes");
                  var scene = EditorSceneManager.NewScene(NewSceneSetup.EmptyScene, NewSceneMode.Single);
                  EditorSceneManager.SaveScene(scene, "Assets/Scenes/Main.unity");
                  EditorBuildSettings.scenes = new[] { new EditorBuildSettingsScene("Assets/Scenes/Main.unity", true) };

                  PlayerSettings.companyName = "FanGame";
                  PlayerSettings.productName = "FanGame";
                  PlayerSettings.SetApplicationIdentifier(NamedBuildTarget.Android, PackageId);
                  PlayerSettings.SetScriptingBackend(NamedBuildTarget.Android, ScriptingImplementation.IL2CPP);
                  PlayerSettings.Android.targetArchitectures = AndroidArchitecture.ARM64;
                  PlayerSettings.Android.minSdkVersion = AndroidSdkVersions.AndroidApiLevel29;
                  PlayerSettings.SetUseDefaultGraphicsAPIs(BuildTarget.Android, false);
                  PlayerSettings.SetGraphicsAPIs(BuildTarget.Android, new[] { UnityEngine.Rendering.GraphicsDeviceType.OpenGLES3 });

                  SetupXR();

                  Directory.CreateDirectory("build/Android");
                  var opts = new BuildPlayerOptions {
                      scenes = new[] { "Assets/Scenes/Main.unity" },
                      locationPathName = "build/Android/FanGame.apk",
                      target = BuildTarget.Android,
                      options = BuildOptions.None
                  };
                  var report = BuildPipeline.BuildPlayer(opts);
                  if (report.summary.result != BuildResult.Succeeded) EditorApplication.Exit(1);
              }

              static void SetupXR() {
                  Directory.CreateDirectory("Assets/XR");
                  XRGeneralSettingsPerBuildTarget perTarget = null;
                  EditorBuildSettings.TryGetConfigObject(XRGeneralSettings.k_SettingsKey, out perTarget);
                  if (perTarget == null) {
                      perTarget = ScriptableObject.CreateInstance<XRGeneralSettingsPerBuildTarget>();
                      AssetDatabase.CreateAsset(perTarget, "Assets/XR/XRGeneralSettingsPerBuildTarget.asset");
                      EditorBuildSettings.AddConfigObject(XRGeneralSettings.k_SettingsKey, perTarget, true);
                  }
                  var xr = perTarget.SettingsForBuildTarget(BuildTargetGroup.Android);
                  if (xr == null) {
                      xr = ScriptableObject.CreateInstance<XRGeneralSettings>();
                      perTarget.SetSettingsForBuildTarget(BuildTargetGroup.Android, xr);
                      xr.name = "Android Settings";
                      AssetDatabase.AddObjectToAsset(xr, perTarget);
                  }
                  var manager = xr.AssignedSettings;
                  if (manager == null) {
                      manager = ScriptableObject.CreateInstance<XRManagerSettings>();
                      manager.name = "Android Providers";
                      xr.AssignedSettings = manager;
                      AssetDatabase.AddObjectToAsset(manager, perTarget);
                  }
                  xr.InitManagerOnStart = true;
                  XRPackageMetadataStore.AssignLoader(manager, "Unity.XR.Oculus.OculusLoader", BuildTargetGroup.Android);
                  EditorUtility.SetDirty(perTarget);
                  AssetDatabase.SaveAssets();
              }
          }
          FILE_EOF
          cat > Packages/manifest.json <<'FILE_EOF'
          {
            "dependencies": {
              "com.unity.xr.management": "4.4.0",
              "com.unity.xr.oculus": "4.1.2",
              "com.unity.modules.androidjni": "1.0.0",
              "com.unity.modules.audio": "1.0.0",
              "com.unity.modules.imgui": "1.0.0",
              "com.unity.modules.jsonserialize": "1.0.0",
              "com.unity.modules.physics": "1.0.0",
              "com.unity.modules.subsystems": "1.0.0",
              "com.unity.modules.ui": "1.0.0",
              "com.unity.modules.xr": "1.0.0"
            }
          }
          FILE_EOF
          cat > ProjectSettings/ProjectVersion.txt <<'FILE_EOF'
          m_EditorVersion: 2022.3.45f1
          FILE_EOF
          sed -i "s/com.yourname.yourfangame/${PACKAGE_ID}/" Assets/Editor/BuildScript.cs

      - uses: actions/cache@v4
        with:
          path: Library
          key: Library-Android-${{ hashFiles('Assets/**', 'Packages/**', 'ProjectSettings/**') }}
          restore-keys: Library-Android-

      - uses: game-ci/unity-builder@v4
        env:
          UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
          UNITY_EMAIL: ${{ secrets.UNITY_EMAIL }}
          UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
        with:
          targetPlatform: Android
          buildMethod: BuildScript.Build
          androidExportType: androidPackage
          versioning: None

      - uses: actions/upload-artifact@v4
        with:
          name: FanGame-APK
          path: build/Android/FanGame.apk
