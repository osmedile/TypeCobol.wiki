fun main(){var s="0";var l=' ';readLine()?.forEach{it.toInt().toString(2).padStart(7,'0').forEach{d->if(l!=d)print(s+if(d=='1')" " else "0 ");print("0");s=" 0";l=d}}}

fun main(){var s="0";var l=' ';readLine()?.onEach{it.toInt().toString(2).padStart(7,'0').onEach{d->if(l!=d)print(s+if(d=='1')" " else "0 ");print("0");s=" 0";l=d}}}


fun main(){var s="0";var l=' ';readLine()?.forEach{it.toInt().toString(2).padStart(7,'0').forEach{
      d->print((if(l!=d)s+if(d=='1')" " else "0 " else "") + "0");s=" 0";l=d
}}}


fun main(){var s="";var l=' ';"CC".forEach{it.toInt().toString(2).padStart(7,'0').forEach{
    d->s+=((if(l!=d)" 0"+if(d=='1')" " else "0 " else "")+"0");l=d}};print(s.trim())}


fun main(){var s="0";"C".fold(' ', {
    l,c->c.toInt().toString(2).padStart(7,'0').reduce({
    _,d->if(l!=d)print(s+if(d=='1')" " else "0 ");print("0");s=" 0";d
    //d->if(l!=d)print(s+if(d=='1')" " else "0 ");print("0");s=" 0";l=d
})})}