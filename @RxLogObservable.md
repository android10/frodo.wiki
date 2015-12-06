<br>
@RxLogObservable Annotation
-----------------

- **@RxLogObservable:** Annotated methods which return ```rx.Observables``` will print the following debug information when emitting items:

<img width="767" alt="frodo_observable" src="https://cloud.githubusercontent.com/assets/1360604/10925000/ee937c08-828a-11e5-97ac-bb13b7d469f8.png">

```java
    @RxLogObservable
    public Observable<List<MyDummyClass>> list() {
        return Observable.just(buildDummyList());
    }
```

@RxLogObservable.Scope Options
-----------------
It is possible to narrow down the debug information shown by adding a debugging scope to @RxLogObservable annotation. 

- **Scope.EVERYTHING:** Logs stream data, schedulers and rx.Observable events. Default.
- **Scope.STREAM:** Logs rx.Observable emitted items plus total execution time.
- **Scope.SCHEDULERS:** Logs schedulers where the annotated rx.Observable operates on.
- **Scope.EVENTS:** Logs rx.Observable events only.
- **Scope.NOTHING:** Turns off logging for the annotated rx.Observable.

```java
    @RxLogObservable(Scope.STREAM)
    public Observable<List<MyDummyClass>> list() {
        return Observable.just(buildDummyList());
    }
```