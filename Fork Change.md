- https://github.com/CesiumGS/cesium-unreal
- https://github.com/xavier150/cesium-unreal-for-MMVS/tree/main

# Cesium for Unreal Fork Changes

This page records the changes present in `mmvs_dev` compared with Cesium for
Unreal `v2.30.0`:

- Base: `v2.30.0` at `ca1d13d264de5ffd7e5e3803de7ce27ce5130ffe`
- Fork: `mmvs_dev` at `67887891299874cf324031fc73ba554e40f5917f`

The comparison covers 8 changed files: 4 for MMVS changes and 4 for upstream
changes merged after `v2.30.0`. Paths and code excerpts refer to the Cesium for
Unreal plugin repository at the fork commit above.

## Dynamic material references

File: `Source/CesiumRuntime/Private/CesiumGltfComponent.cpp`

- In `createPrimitiveMaterialInstance`, when a dynamic material instance is
  created via the tileset lifecycle event receiver, the fork no longer
  reassigns `pBaseMaterial` to the created material's parent and no longer
  clears `pUserDesignatedMaterialAsDynamic`.
- This fixes dynamic material references being lost when using a
  `LifecycleEventReceiver` component.

```cpp
    // pBaseMaterial = pMaterial->Parent.Get();
    // May have changed, but we don't need it from now on:
    // pUserDesignatedMaterialAsDynamic = nullptr;

    /* CESIUM OVERRIDE NOTES:
     * Fix dynamic material references lost when using LifecycleEventReceiver
     * Component. pBaseMaterial = pMaterial->Parent.Get(); and pUserDesignatedMaterialAsDynamic = nullptr;
     */
```

## Custom primitive bounds

Files: `Source/CesiumRuntime/Private/CesiumGltfPrimitiveComponent.h`,
`Source/CesiumRuntime/Private/CesiumGltfPrimitiveComponent.cpp`

- Added the editable, Blueprint-accessible `BoundCustomOffset` and
  `BoundCustomExtend` properties to `UCesiumGltfPrimitiveComponent`, both
  defaulting to zero.
- Added the Blueprint-callable `SetCesiumBoundOverride(CustomOffset,
  CustomExtend)` function to set both values.
- `CalcBounds` adds `BoundCustomOffset` to the bounds origin and
  `BoundCustomExtend` to the box extent.

Added to `CesiumGltfPrimitiveComponent.h`:

```cpp
public:
  // Bound Custom Offset
  UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Tag|CesiumOverride")
  FVector BoundCustomOffset = FVector(0.0f, 0.0f, 0.0f);

  // Bound Custom Extend
  UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Tag|CesiumOverride")
  FVector BoundCustomExtend = FVector(0.0f, 0.0f, 0.0f);

  // Set custom bound
  UFUNCTION(BlueprintCallable, Category = "Tag|CesiumOverride")
  void SetCesiumBoundOverride(FVector CustomOffset, FVector CustomExtend) {
    BoundCustomOffset = CustomOffset;
    BoundCustomExtend = CustomExtend;
  }
```

End of `UCesiumGltfPrimitiveComponent::CalcBounds` in
`CesiumGltfPrimitiveComponent.cpp`:

```cpp
  FBoxSphereBounds bounds =
      maybeBounds.value_or(Super::CalcBounds(LocalToWorld));

  bounds.Origin += BoundCustomOffset;
  bounds.BoxExtent += BoundCustomExtend;

  return bounds;
```

It replaces:

```cpp
  return maybeBounds.value_or(Super::CalcBounds(LocalToWorld));
```

## Dedicated server credits widget

File: `Source/CesiumRuntime/Private/ScreenCreditsWidget.cpp`

- In `UScreenCreditsWidget`'s constructor, `UE_SERVER` builds use Slate's
  default font instead of loading the Roboto font asset.
- This fixes a crash error report on dedicated servers.

```cpp
UScreenCreditsWidget::UScreenCreditsWidget(
    const FObjectInitializer& ObjectInitializer)
    : UUserWidget(ObjectInitializer) {
#if UE_SERVER
  _font =
      FCoreStyle::GetDefaultFontStyle("Regular", 8); // Use default Slate font
#else
  static ConstructorHelpers::FObjectFinder<UFont> RobotoFontObj(
      *UWidget::GetDefaultFontName());
  _font = FSlateFontInfo(RobotoFontObj.Object, 8);
#endif
}
```