fun main(){var s="0";var l=' ';readLine()?.forEach{it.toInt().toString(2).padStart(7,'0').forEach{d->if(l!=d)print(s+if(d=='1')" " else "0 ");print("0");s=" 0";l=d}}}

fun main(){var s="0";var l=' ';readLine()?.onEach{it.toInt().toString(2).padStart(7,'0').onEach{d->if(l!=d)print(s+if(d=='1')" " else "0 ");print("0");s=" 0";l=d}}}


fun main(){var s="0";var l=' ';readLine()?.forEach{it.toInt().toString(2).padStart(7,'0').forEach{
      d->print((if(l!=d)s+if(d=='1')" " else "0 " else "") + "0");s=" 0";l=d
}}}


fun main(){var s="";var l=' ';"CC".forEach{it.toInt().toString(2).padStart(7,'0').forEach{
    d->s+=((if(l!=d)" 0"+if(d=='1')" " else "0 " else "")+"0");l=d}};print(s.trim())}



fun main(){var l=' ';"CC".fold("0",{
    t,c->c.toInt().toString(2).padStart(7,'0').fold(t,{
    t,d->if(l!=d)print(t+if(d=='1')" " else "0 ");print("0");l=d;" 0"
})})}


163
fun main(){var s="0";readLine()?.fold(' ',{
    t,c->c.toInt().toString(2).padStart(7,'0').fold(t,{
        e,d->print((if(e!=d)s+d+" 0" else "0").replace("1",""));s=" 0";d
    })})}

    println("CC".fold("",{a,c->a+c.toInt().toString(2).padStart(7,'0')})
            .replace(Regex("(^|[^0])0"), "$1 00 0")
             .replace(Regex("(^|[^1])1"), "$1 0 0")
             .replace("1","0").trim()
           )


function binstr(val : longint; cnt : byte) : shortstring;
var
  i : longint;
begin
  binstr[0] := char(cnt);
  for i := cnt downto 1 do
   begin
     binstr[i] := char(48 + val and 1);
     val := val shr 1;
   end;
end;     