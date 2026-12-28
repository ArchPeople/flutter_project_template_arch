---
name: add-api-endpoint
description: Consume a REST API endpoint in the Arch Flutter template - add the path to ApiPath, create freezed request/response DTOs, a remote data source returning ApiResult (fpdart Either), register it in get_it, expose it through a feature repository and call it from a cubit. Use for any HTTP/Dio/network/API integration task, including auth headers and interceptors.
---

# Add an API endpoint

Layering (do not skip layers):

```text
Cubit → <Feature>Repository → <Name>Data (core/data/remote) → ApiFetch (Dio)
```

Reference: `lib/core/data/remote/demo_data/` and `lib/features/demo_feature/repository/`.

## 1. Base URL and path

- Base URLs belong in `lib/core/config/config.dart` (`Config`). If the URL differs per environment, put it in `.env` and expose it through `Env` → `Config` (see `manage-environment-config`).
- Endpoint paths go in `lib/core/data/remote/api_path.dart`:

```dart
class ApiPath {
  ApiPath._();

  static const String demoEndpoint = '/movies.json';
  static const String orderListEndpoint = '/orders';
}
```

## 2. DTOs (freezed + json_serializable)

Create `lib/core/data/remote/<name>_data/dto/<name>_request.dart` / `<name>_response.dart`:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'order_response.freezed.dart';
part 'order_response.g.dart';

@freezed
abstract class OrderResponse with _$OrderResponse {
  const factory OrderResponse({
    required String id,
    @JsonKey(name: 'total_price') required int totalPrice,
    @Default([]) List<OrderItemResponse> items,
  }) = _OrderResponse;

  factory OrderResponse.fromJson(Map<String, dynamic> json) =>
      _$OrderResponseFromJson(json);
}
```

- Use `abstract class ... with _$Name` (freezed 3 style), nested objects as separate `@freezed` classes in the same file.
- `build.yaml` enables `explicit_to_json`, so nested `toJson()` works.
- Then run `dart run .arch/generate_env.dart` (runs build_runner). Never edit `*.freezed.dart` / `*.g.dart`.

## 3. Remote data source

`lib/core/data/remote/<name>_data/<name>_data.dart`:

```dart
class OrderData {
  final ApiFetch apiFetch;

  OrderData({required this.apiFetch});

  ApiResult<OrderResponse> fetchOrder({
    required OrderRequest request,
    CancelToken? cancelToken,
  }) async {
    try {
      final data = await apiFetch.postApi(
        url: '${Config.baseUrl}${ApiPath.orderListEndpoint}',
        body: request.toJson(),
        cancelToken: cancelToken,
      );
      return Right(OrderResponse.fromJson(data));
    } catch (e) {
      return Left(BaseFailureResponse(message: 'Failed to fetch order'));
    }
  }
}
```

- Always return `ApiResult<T>` (`Future<Either<BaseFailureResponse, T>>`); never let exceptions escape the data source.
- `ApiFetch` offers `getApi`, `postApi`, `putApi`, `deleteApi` with `url`, `body`, `params` (query), `additionalHeaders`, `cancelToken`. Always forward `cancelToken`.
- If the backend returns an error body, parse it into `BaseFailureResponse` (extend that class if more fields are needed).

## 4. Register the data source

`lib/core/dependencies/modules/remote_data_module.dart`:

```dart
getIt.registerLazySingleton<OrderData>(
  () => OrderData(apiFetch: getIt<ApiFetch>()),
);
```

## 5. Repository

In `lib/features/<feature>/repository/<feature>_repository.dart` declare the method on the abstract class and implement it:

```dart
abstract class OrderListRepository {
  ApiResult<OrderResponse> getOrder({required OrderRequest request, CancelToken? cancelToken});
}

class OrderListRepositoryImpl implements OrderListRepository {
  final OrderData orderData;

  OrderListRepositoryImpl({required this.orderData});

  @override
  ApiResult<OrderResponse> getOrder({required OrderRequest request, CancelToken? cancelToken}) =>
      orderData.fetchOrder(request: request, cancelToken: cancelToken);
}
```

Map/combine data here if the feature needs a different shape than the DTO. Update the registration in `repository_module.dart` (above the mason anchor) to inject `getIt<OrderData>()`.

## 6. Cubit

```dart
Future<void> fetchOrder(String id) async {
  emit(state.copyWith(stateOrderList: ViewState.loading));
  final result = await repository.getOrder(
    request: OrderRequest(id: id),
    cancelToken: _cancelToken,
  );
  if (isClosed) return;
  result.match(
    (failure) => emit(state.copyWith(stateOrderList: ViewState.error, errorMessage: failure.message)),
    (success) => emit(state.copyWith(stateOrderList: ViewState.success, order: success)),
  );
}
```

See `manage-state-with-cubit` for state rules.

## Headers, auth, logging

Global behavior (auth token, refresh, logging, error mapping) belongs in the `InterceptorsWrapper` inside `ApiFetch.initializeDio()` (`lib/core/services/api_fetch/api_fetch.dart`). Per-request headers use `additionalHeaders`. Read tokens from a local data source, not directly from Hive.

## Verify

```bash
dart run .arch/generate_env.dart
flutter analyze
flutter test
```
