---
name: write-tests
description: Write unit, cubit and widget tests for the Arch Flutter template with flutter_test - fake repositories implementing the abstract repository, testing ViewState transitions and fpdart Either results, and pumping feature screens with the required providers, localizations and a controlled screen size for `context.ds` / `context.isTablet`. Use when adding tests, fixing failing tests, or verifying a feature.
---

# Write tests

Run with `flutter test`. Tests live in `test/`, mirroring `lib/` (e.g. `test/features/order_list/cubit/order_list_cubit_test.dart`).

Available: `flutter_test` only. `bloc_test` / `mocktail` are **not** dependencies; use hand-written fakes, or ask the user before adding those dev dependencies (pinned, see `manage-dependencies`).

> The default `test/widget_test.dart` is Flutter's counter sample and does not match this app. Replace it with real tests when you start testing.

## Fake repository

Because cubits depend on the abstract repository, fakes are simple:

```dart
class FakeOrderListRepository implements OrderListRepository {
  Either<BaseFailureResponse, List<OrderResponse>> result = const Right([]);

  @override
  ApiResult<List<OrderResponse>> getOrders({CancelToken? cancelToken}) async => result;
}
```

## Cubit test

```dart
void main() {
  late FakeOrderListRepository repository;
  late OrderListCubit cubit;

  setUp(() {
    repository = FakeOrderListRepository();
    cubit = OrderListCubit(repository: repository);
  });

  tearDown(() => cubit.close());

  test('emits loading then success', () async {
    final states = <ViewState>[];
    final sub = cubit.stream.listen((s) => states.add(s.stateOrderList));

    await cubit.fetchOrders();
    await sub.cancel();

    expect(states, [ViewState.loading, ViewState.success]);
  });

  test('emits error on failure', () async {
    repository.result = const Left(BaseFailureResponse(message: 'x'));
    await cubit.fetchOrders();
    expect(cubit.state.stateOrderList, ViewState.error);
  });
}
```

Make cubit methods return `Future<void>` (not `void`) so tests can await them.

## Data source test

Fake `ApiFetch` (implement it, override `getApi`/`postApi`) to return JSON maps or throw, and assert `Right(dto)` / `Left(BaseFailureResponse)`.

## Widget test

Screens need: the feature cubit, the global `SystemModeCubit` (used by `TextBase`) and localizations. Dynamic sizing (`context.ds`, `context.themeFont`, `context.themePadding`...) reads `MediaQuery` provided by `MaterialApp`, so no size initialization is needed (`ScreenSizeUtil` no longer exists):

```dart
Widget wrap(Widget child, OrderListCubit cubit) {
  return MultiBlocProvider(
    providers: [
      BlocProvider(create: (_) => SystemModeCubit()),
      BlocProvider.value(value: cubit),
    ],
    child: MaterialApp(
      localizationsDelegates: AppLocalizations.localizationsDelegates,
      supportedLocales: AppLocalizations.supportedLocales,
      home: child,
    ),
  );
}
```

The default test surface is 800x600 logical px, which counts as a **tablet** (`width >= ThemeDeviceDimension.tabletScreenWidth`). Set the size explicitly to test the phone layout or both branches of `context.isTablet`:

```dart
void setScreenSize(WidgetTester tester, Size size) {
  tester.view.physicalSize = size;
  tester.view.devicePixelRatio = 1.0;
  addTearDown(tester.view.reset);
}

testWidgets('phone layout', (tester) async {
  setScreenSize(tester, const Size(360, 640));
  await tester.pumpWidget(wrap(OrderListScreen(), cubit));
  // ...
});
```

Pump the **Screen** (not the View) so you inject the cubit with a fake repository instead of `getIt`. If you must pump a View, register fakes in `getIt` in `setUp` and call `getIt.reset()` in `tearDown`.

Find widgets by text, type, or the `Semantics` labels produced by atoms' `accessibilityLabel`.

## Rules

- Test behavior (state transitions, rendered output), not implementation details.
- No real network or Hive in unit/widget tests.
- Import Material via `package:material_ui/material_ui.dart`.

## Verify

```bash
flutter test
flutter analyze
```
