우선 기능 구현에 집중해서 나만의 방식으로 구축(프로젝트 구조 생성?)했는데 관리하기가 너무 힘들다..
좀 더 유의미하게 관리하기 위해 리액트 또는 Next.js 에서 사용하는 디자인 패턴을 학습해 적용해보자!!

어떤 것을 사용할지 고민하고 간단하게 정리하자!


### 아토믹 디자인 패턴
- 아토믹 디자인은 원자(Atoms), 분자(Molecules), 유기체(Organisms), 템플릿(Templates), 페이지(Pages)로 효과적인 인터페이스 시스템을 만든다.
- **원자**는 버튼, 제목, 텍스트 입력 필드와 같은 가장 작은 구성 컴포넌트임. 원자는 모든 컴포넌트들의 기초가 되는 블록이며, 더 이상 분해가 될 수 없는 필수 요소
- **분자**는 2개 이상의 원자로 구성되어 있으며, 하나의 단위로 함께 동작하는 UI 컴포넌트들의 단순한 그룹!
- **유기체**는 분자, 원자 또는 다른 유기체의 그룹으로 구성된 비교적 복잡한 그룹!
  인터페이스의 개별적인 영역을 형성함.
=> 각 컴포넌트에서 데이터를 내려 줄때 props 를 통해 내려준다. (어딘가에 종속되지 않도록 props 를 통해 받음)
 
근데 각 컴포넌트의 상태 값은???  ❓❓❓
그래서 저희는, 각각 컴포넌트의 일반적인 상태 (disabled, focused 등)은 각 컴포넌트에서의 상태를 관리하되 직접적인 사용이 필요한 데이터에 대한 상태는 Page 레벨에서 주입하여 props로 내리는 방안을 선택했습니다.



![](http://3xyh3sqxv063a8xzo5uk2zn1-wpengine.netdna-ssl.com/wp-content/uploads/2019/10/gif.gif)

**실제 폴더 구조**  
![폴더 구조](https://3xyh3sqxv063a8xzo5uk2zn1-wpengine.netdna-ssl.com/wp-content/uploads/2019/10/Screenshot-2019-10-25-at-2.33.30-PM.png)

### ref
- https://medium.com/@inthewalter/atomic-design-for-react-514660f93ba







