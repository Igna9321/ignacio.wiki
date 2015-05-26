E.T.E.1
public class Test1{
public Test1(){ }
public void Test1(){ }//es un método pero con tipo de retorno por lo cual no esta incorrecto el código
public int Test1(){return 0;}
}

E.T.E. 2
public class Test1{
int x;
float y;
public Test1(int x, float y){}
public Test1(float x, int y){} //esta mal este codigo porque esta duplicandose la regla y el compilador no sabria cual usar
public Test1(int y, float x){
}