# Disposable Interface

Common interfaces for resource disposal in Dart.


## Usage

### Basic Disposable

```dart
class MyResource implements Disposable {
  Timer? _timer;
  
  @override
  Future<void> dispose() async {
    _timer?.cancel();
    _timer = null;
  }
}
```

### Chained Disposable

```dart
class MyChainedResource implements ChainedDisposable {
  bool _isDisposed = false;
  
  @override
  Future<void> dispose() async {
    if (_isDisposed) return;
    _isDisposed = true;
    await onDispose();
  }
  
  @override
  Future<void> onDispose() async {
    // Custom cleanup logic
  }
}
```

## API

- `Disposable` - Basic disposal interface
- `ChainedDisposable` - Advanced interface with `onDispose()` hook
- `Disposer` - Function type for cleanup operations