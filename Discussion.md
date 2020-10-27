## 공통


<br>

## Web
- Docker 사용 여부
- fetch 혹은 axios 사용 시 `async/await` vs. `then`
- try ~ catch 구문은 어디에 위치..??
- [Hook 관련 Lint를 적용하는게 나을까요...?](https://www.npmjs.com/package/eslint-plugin-react-hooks)
- 코딩 컨벤션 관련: 함수형 Component 생성 양식
  ```JSX
  const Example = (props) => {
    // 여기서 Hook을 사용할 수 있습니다!
    return <div />;
  }
  ```
  ```JSX
  function Example(props) {
    // 여기서 Hook을 사용할 수 있습니다!
    return <div />;
  }
  ```
<br>

## iOS

#### MARK 주석 순서
1. IBInspectable
2. IBOutlet
3. Properties
4. Lifecycle
5. IBAction
6. Methods
7. Objc
