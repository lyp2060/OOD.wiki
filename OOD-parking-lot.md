## 如何停车
* 从车的角度出发：开进停车场---》经过每一个位置看能不能停-->停进一个位置
* 从停车场的角度出发： 开进停车场---》返回一个能停的位置--》停进一个位置
*  永远从第二个角度出发，从题目的主题出发
* management类常见usercase:
1.  reservation:
2.  serve
3. check out

## 什么是类图
* -表示private, +表示public, #表示protect(只有子类才可以访问）
* 所有动态的信息用recepit类来解决麻烦
## singleton:单例模式
* ensure a class has only one instance, and provide a global point of access to it 
* 当你new完一个instance后，应该只有一个instance?不能无脑的去用
* 和面试官交流是否只有一个parking lot,看面试官反应
* 有一个Private的构造函数
public class Parking Lot {
  private static ParkingLot _instance = Null;
  private List<level> levels;
  
  private ParkingLot() {
    levels = new ArrayList<level>();
  }
  public static ParkingLot getInstance(); #用static,说明是和相关的
  {
    if (_instance==Null) {
      _instance = new ParkingLot();
    }
    return _instance;
  }
}



