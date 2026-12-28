---
name: manage-state-with-cubit
description: Write or modify Cubits and States in the Arch Flutter template (flutter_bloc + equatable + ViewState), including feature cubits, multiple cubits per feature, app-wide global cubits (theme, locale, session), and using BlocProvider, BlocListener, BlocSelector and BlocBuilder correctly. Use for any state-management or business-logic task in the presentation layer.
---

# Manage state with Cubit

Reference: `lib/features/demo_feature/cubit/`, `bricks/feature/__brick__/.../cubit/main/`, `lib/app/global/`.

## State

`<feature>_state.dart` is a `part of '<feature>_cubit.dart'` file (imports live in the cubit file).

```dart
part of 'order_list_cubit.dart';

final class OrderListState extends Equatable {
  final ViewState stateOrderList;
  final List<OrderResponse> orders;
  final String errorMessage;

  const OrderListState({
    required this.stateOrderList,
    required this.orders,
    required this.errorMessage,
  });

  factory OrderListState.initial() => const OrderListState(
        stateOrderList: ViewState.initial,
        orders: [],
        errorMessage: '',
      );

  OrderListState copyWith({
    ViewState? stateOrderList,
    List<OrderResponse>? orders,
    String? errorMessage,
  }) =>
      OrderListState(
        stateOrderList: stateOrderList ?? this.stateOrderList,
        orders: orders ?? this.orders,
        errorMessage: errorMessage ?? this.errorMessage,
      );

  @override
  List<Object?> get props => [stateOrderList, orders, errorMessage];
}
```

Rules:

- Immutable fields, `Equatable`, `initial()` factory, `copyWith`, and **every field in `props`** (otherwise the UI won't rebuild).
- Use `ViewState` (`initial`, `loading`, `success`, `error`) from `core/common/view_state/view_state.dart` for async status. Use one `ViewState` field per independent async operation (e.g. `stateFetch`, `stateSubmit`).
- Prefer non-nullable fields with sensible defaults.

## Cubit

```dart
class OrderListCubit extends Cubit<OrderListState> {
  final OrderListRepository repository;

  OrderListCubit({required this.repository}) : super(OrderListState.initial());

  final CancelToken _cancelToken = CancelToken();

  @override
  Future<void> close() {
    _cancelToken.cancel();
    return super.close();
  }

  Future<void> fetchOrders() async {
    emit(state.copyWith(stateOrderList: ViewState.loading));
    final result = await repository.getOrders(cancelToken: _cancelToken);
    if (isClosed) return;
    result.match(
      (failure) => emit(state.copyWith(stateOrderList: ViewState.error, errorMessage: failure.message)),
      (success) => emit(state.copyWith(stateOrderList: ViewState.success, orders: success)),
    );
  }
}
```

Rules:

- Depend on the **abstract** repository only; never on data sources, `ApiFetch`, `LocalStorage`, or `getIt` inside the cubit.
- Pass `_cancelToken` to every network call; cancel it in `close()`; `if (isClosed) return;` after every `await`.
- Handle `Either` with `result.match(...)` (fpdart); no try/catch needed for repository calls.
- No `BuildContext`, navigation or widgets in cubits. Signal one-off events through state and react in a `BlocListener`.

## Providing cubits

- **Feature cubits** are created in `<feature>_view.dart`:

```dart
MultiBlocProvider(
  providers: [
    BlocProvider(create: (context) => OrderListCubit(repository: getIt<OrderListRepository>())..fetchOrders()),
  ],
  child: const OrderListScreen(),
)
```

- Additional cubits for one feature go in `cubit/<sub_name>/` next to `cubit/main/` and are added to the same `MultiBlocProvider`.
- **Global cubits** (used across features, e.g. `SystemModeCubit`, `LocaleCubit`, auth/session) live in `lib/app/global/<name>/` and are added to the `MultiBlocProvider` in `lib/main.dart`.

## Consuming state in UI

- `BlocListener` (in the screen) for side effects: navigation, dialogs, snackbars (`ShowWidgetUtil`).
- `BlocSelector<Cubit, State, T>` to rebuild only when one field changes (preferred).
- `BlocBuilder` when the whole state is needed.
- Access methods with `context.read<Cubit>()` (e.g. `late final _cubit = context.read<OrderListCubit>();` in the screen state).

## Verify

Write cubit tests (see `write-tests` skill), then:

```bash
flutter analyze
flutter test
```
