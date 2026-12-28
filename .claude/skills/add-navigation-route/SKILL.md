---
name: add-navigation-route
description: Add or change navigation in the Arch Flutter template with go_router - NavigationPath constants, GoRoute entries in router.dart (respecting mason anchors), typed route arguments via NavigationObject + extra, custom transitions with NavigationAnimation, StatefulShellRoute for bottom navigation, and the navigation observer. Use for routing, deep links, passing data between pages, or tab navigation.
---

# Add a navigation route

Files:

- `lib/app/navigation/path/navigation_path.dart` - route path constants
- `lib/app/navigation/router.dart` - the `GoRouter` (`router`) used by `MaterialApp.router`
- `lib/app/navigation/object/` - typed arguments passed via `extra`
- `lib/app/navigation/animation/navigation_animation.dart` - `noTransition`, `fadeTransition`, `slideTransition`
- `lib/app/navigation/observer/navigation_observer.dart` - hooks for analytics/logging

Routes for new features are added automatically by `dart run .arch/mason_feature.dart`. Edit them manually only for extra behavior (arguments, transitions, nesting).

**Never delete or move** the `// @mason-anchor <-- Do not remove` and `// @mason-import-anchor <-- Do not remove` comments. Manually added code goes above them.

## 1. Path

```dart
static String orderDetail = '/order-detail';
// @mason-anchor <-- Do not remove
```

camelCase name, kebab-case path.

## 2. Route with typed arguments

Create `lib/app/navigation/object/order_detail_navigation_object.dart`:

```dart
class OrderDetailNavigationObject extends Equatable {
  final String orderId;

  const OrderDetailNavigationObject({required this.orderId});

  @override
  List<Object?> get props => [orderId];
}
```

Route in `router.dart`:

```dart
GoRoute(
  path: NavigationPath.orderDetail,
  builder: (context, state) {
    final extra = state.extra as OrderDetailNavigationObject?;
    return OrderDetailView(extra: extra);
  },
),
```

Add `final OrderDetailNavigationObject? extra;` to the view constructor and pass values into the cubit. Reference: `DemoNavigationObject` / `DemoFeatureView`.

For deep-linkable values prefer path/query parameters (`/order-detail/:id`, `state.pathParameters['id']`) instead of `extra`, because `extra` is lost on web refresh and deep links.

## 3. Navigate

```dart
context.push(NavigationPath.orderDetail, extra: const OrderDetailNavigationObject(orderId: '1'));
context.go(NavigationPath.landing);   // replace stack
context.pop();
```

Outside widgets (rare), use `Config.navigatorKey`. Navigation is triggered from the UI (e.g. `BlocListener`), never from cubits.

## 4. Custom transition

Use `pageBuilder` with `NavigationAnimation` (see the commented example in `router.dart`):

```dart
GoRoute(
  path: NavigationPath.orderDetail,
  pageBuilder: (context, state) => NavigationAnimation.fadeTransition(
    context, state, const OrderDetailView(), NavigationPath.orderDetail,
  ),
),
```

## 5. Bottom navigation / rail

Use `StatefulShellRoute.indexedStack` so each tab keeps its state; a commented template is at the bottom of `router.dart`. The shell builder returns the scaffold with `NavigationBar`, each `StatefulShellBranch` holds one tab's routes.

## 6. Initial route / guards

`initialLocation` in `router.dart` sets the first page. Implement auth/onboarding guards with GoRouter `redirect`, reading state from a repository or global cubit, not from Hive directly.

## Verify

```bash
flutter analyze
```

Then run the app and navigate to the new route.
