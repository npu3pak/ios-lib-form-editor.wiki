# Известные фичи:

1. Если используются FESection с кастомными view, к которым нужно получать доступ, при выполнении refresh() нужно самостоятельно следить, чтобы эти view не пересоздавались. Например:


```swift
var customView: UIView?

func getSections() -> [FESection] {
    if customView == nil {
        customView = UIView()
    }

    let section = FESection(view: customView!, height: 40)
    return [section]
}
```
