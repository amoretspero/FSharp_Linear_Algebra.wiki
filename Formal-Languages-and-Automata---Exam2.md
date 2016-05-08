### **Exaustive Search**  
Lambda 프로덕션과 Unit 프로덕션이 없다면 Exhaustive search 알고리즘은 항상 어떤 스트링 w가 언어에 속하는지 아닌지 판단할 수 있다.
### **s-Grammar**  
A -> ax (a는 터미널, x는 0개 이상의 variable)이고 (A, a)는 P에서 최대 1번만 있다.
### **Ambiguous CFG**  
어떤 스트링 w가 존재해서 그에 대해 2개 이상의 derivation tree가 존재하면 된다.
### **Unambiguous CFG**  
이 언어가 포함하는 모든 스트링에 대해 오직 하나의 (left most) derivation tree가 있으면 된다.
### **Unambiguous CFL**  
언어를 만드는 Unambiguous한 CFG가 존재하면 된다.
### **Imherently Ambiguous CFL**  
언어를 만드는 모든 Grammar가 Ambiguous하면 된다.
### **Substitution**  
어떤 G = <V, T, S, P>에 대해 A -> x_1 B x_2가 있고, B -> y_1 | y_2 | ... | y_n이면 
A -> x_1 B x_2를 없애고 A -> x_1 y_1 x_2 | x_1 y_2 x_2 | ... | x_1 y_n x_2를 추가한 G' = <V, T, S, P>에 대해 L(G') = L(G)이다.
### **Useful Variable**  
Variable A는 A를 유도 과정중에 포함하는 스트링이 언어에 존재해야 useful하다고 한다. S =>* xAy =>* w인 w가 존재하면 된다.
### **Useless Variable**  
Useful하지 않은 variable.
### **Useless Variable이 없는 Grammar 만들기**  
1) V_1을 공집합으로 둔다.  
2) V_1에 더 이상 원소가 추가되지 않을 때까지 다음을 반복한다.  
V에 속하는 모든 Variable A에 대해 P가 A -> x_1 x_2 ... x_m (x_i in V_1 U T)인 프로덕션을 포함하면 A를 V_1에 추가한다.  
3) P_1은 P에 속하는 모든 프로덕션 중, RHS의 모든 symbol들이 V_1 U T에 속하는 것들만 가져온 집합이다.  
### **Nullable Variable**  
Variable A에서 시작한 유도과정 중 그 결과가 lambda인 유도 과정이 하나라도 있으면 Variable A는 Nullable Variable이라고 한다.
### **Nullable Variable이 없는 Grammar 만들기**  
1) V_n에 람다 프로덕션을 갖는 variable을 모두 추가한다.  
2) V_n에 있는 변수들로만 구성된 프로덕션을 갖는 Variable이 있으면 이를 V_n에 추가한다. 즉, B -> A_1 ... A_k, A_i in V_n (i = 1, ..., k)이면 B를 V_n에 추가.  
이를 V_n에 더 이상 원소가 추가되지 않을 때까지 반복한다.  
3) P_n은 다음 프로덕션을 갖는다. P의 A -> x_1 x_2 ... x_m (x_i in V U T, i >= 1)에 대해 이로부터 이에 존재하는 x_i들 중 Nullable Variable을 lambda로 치환하여
얻을 수 있는 가능한 모든 변형들을 갖는다. 이때, x_1, ..., x_m이 모두 Nullable Variable이면 A -> lambda는 뺀다.  
### **Unit Production**  
A -> B 형태의 프로덕션을 Unit Production이라고 한다.
### **Unit Production이 없는 Grammar 만들기**  
1) Variable간의 종속성 그래프를 그린다. 이 그래프는 Grammar가 Unit Production S -> A를 가질 때만 S에서 A로 가는 간선이 존재한다.  
2) 새로운 Grammar의 P_u에 기존의 P에서 Unit Production이 아닌 모든 생성 규칙들을 추가한다.  
3) 종속성 그래프에서 A =>* B가 존재하는 A, B에 대해서 B -> y_1 | y_2 | ... | y_m(이 프로덕션은 2번에서 얻는 P_u에 있어야 한다)에 대해
A -> y_1 | y_2 | ... | y_m을 추가한다.  
### **Useless Production과 Nullable Variable, Lambda Production, Unit Production이 없는 Grammar 만들기**  
1) Useless Variable 제거  
2) Nullable Variable 제거  
3) Unit Production 제거  
4) Useless Variable 제거  
### **Chomsky Normal Form**  
모든 프로덕션이 A -> BC이거나 A -> a인 Grammar이다. (B, C : Variable, a : terminal)
### **Chomsky Normal Form으로 만들기**  
1) 각 terminal들에 대해서는 terminal t에 대해 B -> t로 가는 프로덕션들을 만들어 준다.  
2) 기존의 문법의 프로덕션에 있던 terminal들은 1번에서 얻는 프로덕션의 LHS에 있는 Variable로 치환해준다.  
3) RHS의 길이가 3 이상인 어떤 프로덕션 A -> B_1 B_2 ... B_n에 대해서 새로운 Variable C_1, C_2, ..., C_(n-2)을 다음과 같이 도입한다.
A -> B_1 C_1, C_1 -> B_2 C_2, C_2 -> B_3 C_3, ..., C_(n-2) -> B_(n-1) B_n
4) 이렇게 구성된 Grammar는 Chomsky Normal Form의 제약조건을 모두 만족한다.  
### **Greibach Normal Form**  
모든 프로덕션이 A -> ax (a : terminal, x : 0개 이상의 variable)의 형태인 Grammar이다.
이 형태의 Grammar로 변형하기 위해서는 현재까지 다루었던 치환이나 Chomsky Normal Form으로 변형하는 기법을 적절히 차용한다.
### **Pushdown Automada**  
M = (Q, SIGMA, GAMMA, delta, q_0, z, F)
### **Transition function delta**  
delta(q_i, a, x) -> (q_j, y)는 입력 심볼이 a, 스택의 TOP이 x, 현재 스테이트가 q_i일 때 여기에서
q_j 스테이트로 가면서 스택에서 x를 꺼내고 y를 집어넣는 트랜지션이 있을 때 존재한다.
### **Instanataneous Description of PDA**  
(q, w, u)는 현재 CU의 state가 q, 읽을 차례인 입력이 w, 스택의 TOP이 u임을 나타낸다.
### **Notation for move**  
(q_1, aw, bx) ㅏ (q_2, w, yx)는 delta(q_1, a, b)가 (q_2, y)를 포함할 때만 가능하다.
### **PDA's language**  
L(M) = {w in SIGMA* : (q_0, w, z) ㅏ*_M (p, lambda, u), p in F, u in GAMMA*}이다. 즉, 풀어서 말하면 주어진 PDA M이 accept하는 언어는
주어진 스트링을 시작 스테이트인 q_0와 첫 스택 심볼인 z만 있는 상태의 스택에서 읽기 시작하여 최종적으로 Final State들 중 하나에 도달하고
더이상 읽을 스트링이 없도록 하는 스트링들이다. 스택의 상태는 신경쓰지 않는다.
### **Grammar를 받아들이는 NPDA 만들기**  
1) 주어진 Grammar를 Greibach Normal Form으로 변형한다.  
2) M = ({q_0, q_1, q_f}, T, V U {z}, delta, q_0, z, {q_f})로 정의한다.  
3) Transition function인 delta는 다음과 같이 정의한다.
delta(q_0, lambda, z) = {(q_1, Sz)}
P에 속하는 각 프로덕션 A -> au에 대해 delta(q_1, a, A)는 (q_1, u)를 원소로 갖도록 한다.
delta(q_1, lambda, z) = {(q_f, z)}이다.
### **Empty Stack Requirement**  
스택이 비어있을 때만 유일한 Final State인 q_f에 들어갈 수 있다.
### **Restricted Transition Form**  
모든 a in SIGMA U {lambda}에 대해 모든 트랜지션은 다음 형태를 가진다.
delta(q_i, a, A) = {c_1, ..., c_i, ..., c_n} where c_i = (q_j, lambda) or c_i = (q_j, BC)
### **NPDA에서 Grammar 만들기**  
1) NPDA M에 있는 모든 delta(q_i, a, A) = (q_j, lambda)에 대해 G는 (q_i A q_j)->a를 갖는다.  
2) NPDA M에 있는 모든 delta(q_i, a, A) = (q_j, BC)에 대해 G는 (q_i A q_k) -> a(q_j B q_l)(q_l C q_k)를 갖는다.  
이때 q_k와 q_l은 M의 Q에서 모든 가능한 경우를 고려한다.
3) G의 Start Symbol은 (q_0 z q_f)이다.  
### **DPDA and Deterministic CFL**  
PDA M이 DPDA이기 위한 조건은 다음과 같다.
모든 q in Q, a in SIGMA U {lambda} and b in GAMMA에 대해
1) delta(q, a, b)는 최대 1개의 원소를 갖는다.  
2) 만약 delta(q, lambda, b)가 비어있지 않으면, 모든 c in SIGMA에 대해 delta(q, c, b)는 비어있어야 한다.  
### **Pumping Lemma for CFL**  
L이 infinite CFL이라고 가정하자. 그렇다면 길이가 m 이상인, L에 속하는 모든 문자열 w가
u v^i x y^i z (i >= 0) in L을 만족하도록 
w = uvxyz (|vxy| <= m AND |vy| >= 1)로 분해될 수 있는 m이 존재한다.
### **Linear Language**  
CFL이 Linear CFG G를 가져서 L = L(G)가 성립하면 L은 Linear Language이다.
### **Linear Grammar**  
모든 프로덕션에 Non-terminal이 1개 이하로 있으면 된다.
### **Pumping Lemma for Linear Language**  
L이 infinite Linear Language라고 가정하자. 그렇다면 길이가 m 이상인, L에 속하는 모든 문자열 w가
u v^i x y^i z (i >= 0) in L을 만족하도록
w = uvxyz (|uvyz| <= m AND |vy| >= 1)로 분해될 수 있는 m이 존재한다.
### **Closure Properties for CFLs**  
CFL은 Union, Concatenation, Star-Closure에 대해서 닫혀있다.
CFL은 Intersection, Complementation에 대해서 닫혀있지 않다.
L1이 CFL이고 L2가 정규언어면 L1와 L2의 Intersection은 CFL이다.
### **Empty Language Detection**  
CFG G = (V, T, S, P)가 주어지면 L(G)가 비어있는지 아닌지 판단할 수 있는 알고리즘이 존재한다.
Starting Symbol S가 Useless Variable인지 체크한다.
Useful이면 S 에서 시작해서 T*로 가는 프로덕션이 존재한다.(Useful Variable의 정의)
Useless이면 어떤 입력 문자열이 들어와도 입력 후에 반드시 S에서 시작해야 하는데
S가 어떠한 프로덕션에서도 쓰이지 않으므로 프로덕션을 진행할 수 없어서 실패한다.
### **Inifinite Language Detection**  
CFG G = (V, T, S, P)가 주어지면 L(G)가 Infinite한지 아닌지 판단할 수 있는 알고리즘이 존재한다.
Nullable, Useless Variable이 없고, Unit Production이 없는 동치인 Grammar로 바꾼 후,
Useful Variable들로 이루어진 Loop가 존재하는지 확인한다.
존재한다면 그 Loop에서 무한히 많은 문자열이 만들어진다.
존재하지 않는다면 어떤 Useful Variable도 2번 이상 지날 수 없으므로
반드시 Production은 종료된다.
  
  
  
  
### **Non-deterministic인 것을 증명**  
???

### **Deterministic인 것을 증명**  
dpda가 존재함을 보인다.

### **Unambiguous인 것을 증명** 
unambiguous한 Grammar가 하나라도 있음을 보인다.

### **Ambiguous인 것을 증명**  
???

### **Non-linear인 것을 증명**  
Pumping lemma for linear languages 이용

### **Linear인 것을 증명**  
Linear grammar가 존재함을 보인다.

### **Context-free language인 것을 증명**  
CFG가 존재함을 보인다.

### **Context-free language가 아님을 증명**  
Pumping lemma for CFLs 이용  

### **Non-deterministic & Ambiguous & Linear**  
L = {a^n b^n c^m | n, m > 0} U {a^n b^m c^m | n, m > 0}  
Harrison 1978을 참고하면 Ambiguous임을 알 수 있다.  
S -> S1 | S2, S1 -> S1c | A, A -> aAb | lambda, S2 -> aS2 | B, B -> bBc | lambda.  

### **Non-deterministic & Ambiguous & Non-linear**  
L = {a^n b^m c^m d^n | n, m > 0} U {a^n b^n c^m d^m | n, m > 0}    
이 Language의 경우 둘 사이의 공통부분인 {a^n b^n c^n d^n | n > 0}을 unambiguous하게 파싱할 수 없다는 것이 알려져 있다.  
Non-linear임을 증명하기 위해서는 Pumping Lemma를 이용한다.

### **Non-deterministic & Unambiguous & Linear**  
L = {a^n b^n | n > 0} U {a^n b^2n | n > 0}
이 Language의 경우 S -> S1 | S2, S1 -> aS1b | ab, S2 -> aS2bb | abb 라는 Unambiguous & Linear한 문법이 존재한다.  
Non-deterministic에 대한 증명은 책 또는 수업 자료를 참고한다.
(귀류법 이용, Deterministic이라고 가정하면 a^n b^n c^n이 CFL이라는 모순된 결과를 얻는다.)  

### **Non-deterministic & Unambiguous & Non-linear**  
L_3 = {ww^R | w in {a, b}*}, L_p = L(G = ({S}, {(, )}, S, {S -> SS, S -> (S), S -> ()}))이라고 할 때,
L_3 U L_p는 Non-deterministic & Unambiguous & Non-linear이다.(구글, 스택오버플로우 참고.) 

### **Deterministic & Unambiguous**   
모든 Deterministic CFL은 Unambiguous하다.

### **Deterministic & Unambiguous & Linear**  
L = {a^n b^n | n >= 1}  
모든 Deterministic CFL은 Unambiguous하고, S -> aSb | ab가 존재한다.  

### **Deterministic & Unambiguous & Non-linear**  
L = {a^n b^n a^m b^m | n, m >= 1}  
DPDA가 존재하고, Pumping Lemma를 쓰면 Non-linear임을 보일 수 있다.

### **Deterministic & Ambiguous**  
모든 Deterministic CFL은 Unambiguous하다.

### **만드는 언어가 Infinite함을 증명**  
Useful variable로 이루어진 루프가 있음을 보인다.

### **예시들**  
**L = {a^n b^n c^m | n, m >= 0} U {a^n b^m c^m | n, m >= 0}** -> Non-deterministic & Linear & Ambiguous  
**L = {w in SIGMA* : n_a(w) = n_b(w)}** -> Deterministic & Non-linear(linear pumping lemma)  
**L = {a^n b^m | m = 2(n-1), n >= 1}** -> Non-deterministic & Non-linear(?)  
**L = {a^m b^n c^p d^q | m+n=p+q}** -> Production(S -> aSd|A|B, A -> aAc|C, B -> bBd|C, C -> bCc|lambda),  
**L = {a^n b^n | n >= 1} U {a^n b^2n | n >= 1}** -> Non-deterministic &   
**L = {ww | w in {a, b}*}** -> Not CFL  
**L = {w | n_a(w) = n_b(w)}** -> Non-linear  