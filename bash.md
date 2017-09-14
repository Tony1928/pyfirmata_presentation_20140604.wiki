---
`cut -c 12- || cut -d ' ' -f 1 `
[http://linux.vbird.org/linux_basic/0320bash.php](http://linux.vbird.org/linux_basic/0320bash.php)

---
`nl file| wc -l` `cat -n file| wc -l`
[http://linux.vbird.org/linux_basic/0220filemanager.php](http://linux.vbird.org/linux_basic/0220filemanager.php)


---
`sed command`
[http://sed.sourceforge.net/sed1line_zh-CN.html](http://sed.sourceforge.net/sed1line_zh-CN.html)
<br>
[http://linux.vbird.org/linux_basic/0330regularex.php#sed](http://linux.vbird.org/linux_basic/0330regularex.php#sed)
<br>
[https://stackoverflow.com/questions/114814/count-non-blank-lines-of-code-in-bash](https://stackoverflow.com/questions/114814/count-non-blank-lines-of-code-in-bash)

---
`psycho in github to test library based web development` <br>
<pre>
proc.erl                psycho_log.erl        psycho_static.erl
psycho_auth.erl         psycho_mime.erl       psycho_tests.erl
psycho_datetime.erl     psycho_multipart.erl  psycho_util.erl
psycho_debug.erl        psycho_opt.erl        sample_echo.erl
psycho_devmode.erl      psycho_reloader.erl   sample_hello.erl
psycho.erl              psycho_route.erl      sample_middleware.erl
psycho_erlydtl.erl      psycho_server.erl     sample_proc.erl
psycho_handler.erl      psycho_socket.erl     sample_rest.erl
psycho_handler_sup.erl  psycho_static2.erl    sample_static.erl

for ff in $fl; do echo $ff; done

history|grep \> |less
history|grep \= |less
fl=`ls *erl` or fl=$(ls *erl)
for ff in $fl; do nl $ff.erl| sed '/^\s*$/d;/\%/d' |wc -l; done
for ff in $fl; do echo $ff; nl $ff| sed '/^\s*$/d;/\%/d' |wc -l ; done
for ff in $fl; do nl $ff| sed '/^\s*$/d;/\%/d' |wc -l ; done

nnlist=`cat nn`
for n in $nnlist; do  (( sum +=n )); echo $n, $sum;done
</pre>

---
>ls *erl > erlfile<br>
v_erlfile=$(ls *erl)
<pre>
for v in $v_erlfile; do echo $v;done
</pre>


---
`for command`
[http://linux.vbird.org/linux_basic/0340bashshell-scripts.php#for](http://linux.vbird.org/linux_basic/0340bashshell-scripts.php#for)
<br>
>filelist=$(ls ${dir})        # 列出所有在該目錄下的檔案名稱
for filename in ${filelist}
do
	perm=""
	test -r "${dir}/${filename}" && perm="${perm} readable"
	test -w "${dir}/${filename}" && perm="${perm} writable"
	test -x "${dir}/${filename}" && perm="${perm} executable"
	echo "The file ${dir}/${filename}'s permission is ${perm} "
done

---
`add a number`
<br>
[https://stackoverflow.com/questions/6348902/how-can-i-add-numbers-in-a-bash-script](https://stackoverflow.com/questions/6348902/how-can-i-add-numbers-in-a-bash-script)
<br>
>num=5
 x=6
 (( num += x ))
 echo $num   # ==> 11

---
`echo "$input" | wc -w`
<br>
`cat filename| wc -w`

---
`printenv` `( set -o posix ; set ) | less`
<br>
[https://askubuntu.com/questions/275965/how-to-list-all-variables-names-and-their-current-values](https://askubuntu.com/questions/275965/how-to-list-all-variables-names-and-their-current-values)
