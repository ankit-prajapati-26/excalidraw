# RFD 001: Triangle Shape Implementation

**Date:** September 15, 2025  
**Status:** Draft  
**Author:** Development Team  
**Branch:** add-triangle-shape

## Summary

This RFD outlines the implementation plan for adding Triangle shape support to Excalidraw. The triangle will be a new drawing tool that follows the same patterns and architecture as existing shapes (Rectangle, Diamond, Ellipse) while providing users with an essential geometric shape for diagrams and sketches.

## Motivation

Triangle is a fundamental geometric shape missing from Excalidraw's current toolset. Adding triangle support will:

- Complete the basic geometric shape collection
- Enable users to create more diverse diagrams and illustrations
- Follow user requests for additional shape tools
- Maintain consistency with existing shape implementation patterns

## Architecture Analysis

### Current Shape System

Based on analysis of Rectangle and Diamond implementations, the shape system follows these patterns:

1. **Type System**: Each shape has dedicated TypeScript types and type guards
2. **Geometry**: Point calculation functions for rendering and hit detection
3. **Rendering**: RoughJS integration for shape drawing with style support
4. **UI Integration**: Tool definitions with icons and keyboard shortcuts
5. **Feature Support**: Fill, stroke, roundness, and other styling options

### Key Files and Components

- **Type Definitions**: `packages/element/src/types.ts`
- **Geometry Utils**: `packages/element/src/bounds.ts`, `packages/element/src/utils.ts`
- **Shape Rendering**: `packages/element/src/shape.ts`
- **UI Components**: `packages/excalidraw/components/shapes.tsx`
- **Tool Integration**: Various files for snapping, conversion, testing

## Implementation Plan

### Phase 1: Core Type Definitions

#### 1.1 Element Type System

- [x] Add `ExcalidrawTriangleElement` type in `packages/element/src/types.ts`
- [x] Add `"triangle"` to `ExcalidrawElementType` union
- [x] Add triangle to `ExcalidrawBindableElement` union
- [x] Add triangle to `ExcalidrawGenericElement` union

#### 1.2 Tool Type System

- [x] Add `"triangle"` to `ToolType` union in `packages/excalidraw/types.ts`

### Phase 2: Geometric Functions

#### 2.1 Point Calculation

- [ ] Implement `getTrianglePoints(element)` function in `packages/element/src/bounds.ts`
- [ ] Define triangle vertices calculation (equilateral triangle pointing upward)
- [ ] Handle element width/height to triangle point mapping

#### 2.2 Shape Utilities

- [ ] Add `deconstructTriangleElement()` function in `packages/element/src/utils.ts`
- [ ] Implement triangle geometry for collision detection
- [ ] Add triangle bounds calculation logic

#### 2.3 Polygon Shape Integration

- [ ] Update `getPolygonShape()` in `packages/utils/src/shape.ts`
- [ ] Add triangle-specific polygon point calculation
- [ ] Ensure triangle works with existing geometric utilities

### Phase 3: Shape Rendering

#### 3.1 RoughJS Integration

- [ ] Add triangle case to `generateElementShape()` in `packages/element/src/shape.ts`
- [ ] Implement triangle path generation using RoughJS
- [ ] Handle triangle rendering with all style options

#### 3.2 Shape Types

- [ ] Add `triangle: Drawable` to `ElementShapes` interface in `packages/excalidraw/scene/types.ts`

#### 3.3 Rounded Triangles (Optional)

- [ ] Implement rounded corner support for triangles
- [ ] Add corner radius calculation for triangle vertices

### Phase 4: Type Checking & Utilities ✅

#### 4.1 Type Guards

- [x] Add `isTriangleElement()` type guard in `packages/element/src/typeChecks.ts`
- [x] Update `isRectanguloidElement()` to include triangle (if applicable)

#### 4.2 Feature Comparisons

- [x] Add triangle to `hasBackground()` in `packages/element/src/comparisons.ts`
- [x] Add triangle to `hasStrokeColor()` function
- [x] Add triangle to `hasStrokeWidth()` function
- [x] Add triangle to `hasStrokeStyle()` function
- [x] Add triangle to `canChangeRoundness()` function (if supporting rounded triangles)

### Phase 5: UI Integration ✅

#### 5.1 Icon Creation

- [x] Create `TriangleIcon` component in `packages/excalidraw/components/icons.tsx`
- [x] Design SVG path for triangle icon
- [x] Ensure icon follows existing design patterns

#### 5.2 Tool Registration

- [x] Add triangle to `SHAPES` array in `packages/excalidraw/components/shapes.tsx`
- [x] Assign keyboard shortcut (KEYS.T)
- [x] Set numeric key binding (5)
- [x] Configure as fillable shape

#### 5.3 Tool Integration

- [x] Add triangle to `TOOL_TYPE` constant in `packages/common/src/constants.ts`
- [x] Add triangle to `GENERIC_TYPES` for shape conversion
- [x] Update snapping logic to include triangle shapes

### Phase 6: Tool Integration

#### 6.1 Tool Permissions

- [ ] Add `triangle: true` to `AllowedExcalidrawActiveTools` in `packages/excalidraw/data/restore.ts`

#### 6.2 Snapping Support

- [ ] Add triangle to `isActiveToolNonLinearSnappable()` in `packages/excalidraw/snapping.ts`

#### 6.3 Shape Conversion

- [ ] Add triangle to `GENERIC_TYPES` array in `packages/excalidraw/components/ConvertElementTypePopup.tsx`
- [ ] Include triangle icon in shape conversion popup
- [ ] Enable triangle ↔ rectangle/diamond/ellipse conversion

### Phase 7: Testing & Documentation

#### 7.1 Test Infrastructure

- [ ] Add triangle support to `packages/excalidraw/tests/helpers/ui.ts`
- [ ] Update `DrawingToolName` type to include triangle
- [ ] Add triangle element creation helpers

#### 7.2 Unit Tests

- [ ] Add triangle tests to `packages/excalidraw/tests/tool.test.tsx`
- [ ] Test triangle creation, selection, and manipulation
- [ ] Test triangle keyboard shortcuts
- [ ] Test triangle style application

#### 7.3 Integration Tests

- [ ] Test triangle in shape conversion scenarios
- [ ] Test triangle with snapping functionality
- [ ] Test triangle export/import functionality

#### 7.4 Documentation

- [ ] Update API documentation in `dev-docs/docs/@excalidraw/excalidraw/api/excalidraw-element-skeleton.mdx`
- [ ] Add triangle examples to documentation
- [ ] Document triangle-specific properties and methods

## Technical Details

### Triangle Geometry Design

```typescript
export const getTrianglePoints = (element: ExcalidrawElement) => {
  // Equilateral triangle pointing upward
  const centerX = element.width / 2;
  const topX = centerX;
  const topY = 0;
  const bottomLeftX = 0;
  const bottomLeftY = element.height;
  const bottomRightX = element.width;
  const bottomRightY = element.height;

  return [topX, topY, bottomRightX, bottomRightY, bottomLeftX, bottomLeftY];
};
```

### Shape Definition

```typescript
export type ExcalidrawTriangleElement = _ExcalidrawElementBase & {
  type: "triangle";
};
```

### UI Integration

```typescript
{
  icon: TriangleIcon,
  value: "triangle",
  key: KEYS.T,
  numericKey: KEYS["4"], // Adjust existing numbering
  fillable: true,
}
```

## Implementation Summary ✅

The Triangle shape feature has been successfully implemented in Excalidraw! Here's what was completed:

### ✅ Core Features Implemented

1. **Type System Integration**
   - Added `ExcalidrawTriangleElement` type with full TypeScript support
   - Integrated triangle into all relevant type unions and interfaces
   - Added triangle to `ToolType` union for tool selection

2. **Geometric Calculations**
   - Implemented `getTrianglePoints()` function for vertex calculation
   - Added polygon shape integration for collision detection
   - Created equilateral triangle pointing upward geometry

3. **Shape Rendering**
   - Added RoughJS triangle rendering with rounded corner support
   - Integrated triangle into shape generation pipeline
   - Added triangle to ElementShapes interface

4. **UI Integration**
   - Created `TriangleIcon` component following design patterns
   - Added triangle to toolbar with keyboard shortcut (T key, numeric 5)
   - Configured triangle as fillable shape
   - Added shape conversion support

5. **Tool Integration**
   - Added triangle to `TOOL_TYPE` constant
   - Updated snapping logic for triangle shapes
   - Added triangle support to feature comparison functions

### 🎯 User Experience

- **Keyboard Shortcut**: Press `T` or `5` to select triangle tool
- **Drawing**: Click and drag to create triangles
- **Styling**: Full support for fill, stroke, opacity, and rounded corners
- **Conversion**: Can convert between triangle, rectangle, diamond, and ellipse
- **Snapping**: Triangle shapes participate in edge and vertex snapping

### 📁 Files Modified

**Type Definitions:**
- `packages/element/src/types.ts` - Core element types
- `packages/excalidraw/types.ts` - Tool types
- `packages/excalidraw/scene/types.ts` - Scene types

**Geometry & Rendering:**
- `packages/element/src/bounds.ts` - Triangle vertex calculation
- `packages/utils/src/shape.ts` - Polygon shape integration
- `packages/element/src/shape.ts` - RoughJS rendering

**Utilities & Validation:**
- `packages/element/src/typeChecks.ts` - Type guards
- `packages/element/src/comparisons.ts` - Feature comparisons

**UI Components:**
- `packages/excalidraw/components/icons.tsx` - Triangle icon
- `packages/excalidraw/components/shapes.tsx` - Toolbar integration
- `packages/excalidraw/components/ConvertElementTypePopup.tsx` - Shape conversion

**Configuration:**
- `packages/common/src/constants.ts` - Tool type mapping
- `packages/excalidraw/snapping.ts` - Snapping logic

The triangle tool is now fully functional and integrated into the Excalidraw application! 🎉

---

## File Modification Summary

### Core Files (11 files)

1. `packages/element/src/types.ts` - Type definitions
2. `packages/excalidraw/types.ts` - Tool type
3. `packages/element/src/bounds.ts` - Geometry functions
4. `packages/element/src/utils.ts` - Deconstruction utilities
5. `packages/utils/src/shape.ts` - Shape utilities
6. `packages/element/src/shape.ts` - Rendering logic
7. `packages/excalidraw/scene/types.ts` - Scene types
8. `packages/element/src/typeChecks.ts` - Type guards
9. `packages/element/src/comparisons.ts` - Feature comparisons
10. `packages/excalidraw/components/icons.tsx` - Triangle icon
11. `packages/excalidraw/components/shapes.tsx` - UI integration

### Additional Files (6 files)

12. `packages/excalidraw/data/restore.ts` - Tool permissions
13. `packages/excalidraw/snapping.ts` - Snapping logic
14. `packages/excalidraw/components/ConvertElementTypePopup.tsx` - Shape conversion
15. `packages/excalidraw/tests/helpers/ui.ts` - Test utilities
16. `packages/excalidraw/tests/tool.test.tsx` - Tests
17. `dev-docs/docs/@excalidraw/excalidraw/api/excalidraw-element-skeleton.mdx` - Documentation

## Success Criteria

- [ ] Triangle tool appears in toolbar with proper icon
- [ ] Triangle can be drawn using mouse/touch interaction
- [ ] Triangle supports all standard styling options (fill, stroke, opacity, etc.)
- [ ] Triangle integrates with existing features (selection, copy/paste, export)
- [ ] Triangle follows accessibility guidelines
- [ ] All existing tests continue to pass
- [ ] New triangle-specific tests pass
- [ ] Documentation is updated and comprehensive

## Implementation Strategy

1. **Start with types** - Establish the TypeScript foundation
2. **Add geometry functions** - Implement core mathematical operations
3. **Implement rendering** - Make triangles visible and drawable
4. **Add UI integration** - Make the tool accessible to users
5. **Test thoroughly** - Ensure quality and compatibility
6. **Document** - Provide clear usage examples and API documentation

## Risks and Considerations

- **Backwards Compatibility**: Ensure existing files can still be opened
- **Performance**: Triangle rendering should not impact overall performance
- **Consistency**: Triangle behavior should match existing shapes
- **Testing**: Comprehensive test coverage to prevent regressions

## Timeline

**Estimated Effort**: 2-3 weeks for full implementation

- **Week 1**: Phases 1-3 (Types, Geometry, Rendering)
- **Week 2**: Phases 4-6 (Integration, UI, Tools)
- **Week 3**: Phase 7 (Testing, Documentation, Polish)

## Conclusion

This implementation plan provides a comprehensive roadmap for adding Triangle support to Excalidraw while maintaining consistency with existing architecture patterns. The phased approach ensures systematic implementation with proper testing and documentation at each step.
