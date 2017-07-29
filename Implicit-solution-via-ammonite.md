```scala
Welcome to the Ammonite Repl 1.0.0
(Scala 2.12.2 Java 1.8.0_101)
If you like Ammonite, please support our development at www.patreon.com/lihaoyi
@ import implicits._ 
import implicits._
@   val Bool = "Boolean" :: Type 
Bool: Typ[Term] with Subs[Typ[Term]] = Boolean
@   val BoolInd = ("true" ::: Bool) |: ("false" ::: Bool) =: Bool 
BoolInd: ConstructorSeqTL[shapeless.::[shapeless.HNil, shapeless.::[shapeless.HNil, shapeless.HNil]], Term, shapeless.::[Term, shapeless.::[Term, shapeless.HNil]]] = ConstructorSeqTL(
  Cons(true, IdShape(), Cons(false, IdShape(), Empty())),
  Boolean
)
@ BoolInd.rec(Bool) 
res3: Func[Term, Func[Term, Func[Term, Term]]] = (RecDataSym(true : (Boolean : 𝒰 _0)) : (Boolean : 𝒰 _0)) ↦ ((RecDataSym(false : (Boolean : 𝒰 _0)) : (Boolean : 𝒰 _0)) ↦ (rec(Boolean : 𝒰 _0)(Boolean : 𝒰 _0)(RecDataSym(true : (Boolean : 𝒰 _0)) : (Boolean : 𝒰 _0))(RecDataSym(false : (Boolean : 𝒰 _0)) : (Boolean : 𝒰 _0))))
@ desugar(BoolInd.rec(Bool)) 
res4: Desugared = ammonite.$sess.cmd2.BoolInd.rec[provingground.HoTT.Term, provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.Term]]], provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.FuncLike[provingground.HoTT.Term,provingground.HoTT.Term]]]](ammonite.$sess.cmd1.Bool)(provingground.induction.ConstructorSeqMapper.cons[shapeless.HNil :: shapeless.HNil, shapeless.HNil, provingground.HoTT.Term, provingground.HoTT.Term, provingground.HoTT.Term, provingground.HoTT.Term :: shapeless.HNil, provingground.HoTT.Term, provingground.HoTT.Term, provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.Term]], provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.FuncLike[provingground.HoTT.Term,provingground.HoTT.Term]]](provingground.induction.ConstructorPatternMapper.idTargMapper[provingground.HoTT.Term, provingground.HoTT.Term], provingground.induction.ConstructorSeqMapper.cons[shapeless.HNil, shapeless.HNil, provingground.HoTT.Term, provingground.HoTT.Term, provingground.HoTT.Term, shapeless.HNil, provingground.HoTT.Term, provingground.HoTT.Term, provingground.HoTT.Func[provingground.HoTT.Term,provingground.HoTT.Term], provingground.HoTT.FuncLike[provingground.HoTT.Term,provingground.HoTT.Term]](provingground.induction.ConstructorPatternMapper.idTargMapper[provingground.HoTT.Term, provingground.HoTT.Term], provingground.induction.ConstructorSeqMapper.empty[provingground.HoTT.Term, provingground.HoTT.Term])))
```