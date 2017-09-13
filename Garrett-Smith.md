---
###Garrett Smith
[]()
<pre>
About
I’m Garrett Smith. I’m a programmer at CloudBees. 
I’m interested in how humans solve problems, either intentionally or inadvertently. 
I tend to use a lot of Erlang in my work and personal projects because it’s a great general purpose tool. 
To get things to talk to one another, I like 0MQ.
I’m the creator MongoDB Is Web Scale and a number of other videos that are guaranteed to offend and scar.
To keep up to date on videos, blog posts and other work, Twitter is the best option at the moment.

Links
YouTube: http://www.youtube.com/gar1t
Twitter: https://twitter.com/gar1t
Github: https://github.com/gar1t
e2: http://e2project.org
</pre>
<br>
<pre style="color:green">
The build vs. buy consideration is as old as the software industry itself. The explosion of quality open source software gives us even more buy options (even if we’re not paying for licenses). Changes are good that you’ll find something on github that is close to meeting your needs.

The problem with buy options has always been that you’re taking a solution to someone else’s problem and applying it to your own. You must often adapt the off-the-shelf component to meet your needs – or, worse, adapt your needs to the software!
</pre>

---

---
###e2 project a light otp ` 16 erl file in src` ` 1600 code `
<br>
[http://e2project.org/tutorial.html](http://e2project.org/tutorial.html)
<br>
>start_link/1 is called in the context of the client process. init/1 is called in the context of the server process.

<pre>
================================================================================
e2_application.erl      e2_log.erl          e2_reloader.erl      e2_supervisor.erl
e2_application_sup.erl  e2_log_handler.erl  e2_service.erl       e2_task.erl
e2_debug.erl            e2_opt.erl          e2_service_impl.erl  e2_task_impl.erl
e2_lock.erl             e2_publisher.erl    e2_simple_task.erl   e2_task_supervisor.erl
================================================================================
e2 project 
erlfile=$(ls *erl)
echo $erlfile|wc -w
for ff in $erlfile; do echo $ff; nl $ff| sed '/^\s*$/d;/\%/d' |wc -l >> nn; done
vnn=$(cat nn)

sum=0
for n in $vnn; do  (( sum +=n )); echo $n, $sum;done
</pre>

<pre>
@:~/ddsh/e2/src$ sum=0
@:~/ddsh/e2/src$ for n in $vnn; do  (( sum +=n )); echo $n, $sum;done
76, 76  20, 96  151, 247  147, 394  
31, 425  59, 484  212, 696  141, 837  
96, 933  175, 1108  87, 1195  21, 1216  
112, 1328  133, 1461  38, 1499  76, 1575
</pre>

---
###psycho ` 27 erlfile in src` ` 2800 lines of code`
[https://github.com/gar1t/psycho](https://github.com/gar1t/psycho)
<pre>

erlfile=$(ls *erl)
echo $erlfile|wc -w
========================================================================
proc.erl             psycho_handler.erl      psycho_route.erl    sample_echo.erl
psycho_auth.erl      psycho_handler_sup.erl  psycho_server.erl   sample_hello.erl
psycho_datetime.erl  psycho_log.erl          psycho_socket.erl   sample_middleware.erl
psycho_debug.erl     psycho_mime.erl         psycho_static2.erl  sample_proc.erl
psycho_devmode.erl   psycho_multipart.erl    psycho_static.erl   sample_rest.erl
psycho.erl           psycho_opt.erl          psycho_tests.erl    sample_static.erl
psycho_erlydtl.erl   psycho_reloader.erl     psycho_util.erl
========================================================================

for ff in $erlfile; do echo $ff; nl $ff| sed '/^\s*$/d;/\%/d' |wc -l >> nn; done
vnn=$(cat nn)
sum=0
for n in $vnn; do  (( sum +=n )); echo $n, $sum;done
========================================================================
163, 163  44, 207  57, 264  148, 412
5, 417  58, 475  33, 508  404, 912
30, 942  4, 946  57, 1003  162, 1165
212, 1377  66, 1443  88, 1531  69, 1600
122, 1722  155, 1877  109, 1986  418, 2404
350, 2754  8, 2762  7, 2769  78, 2847
17, 2864  16, 2880  4, 2884
</pre>

---
###erl-zmq
<pre>
============================
czmq_benchmark.erl  czmq.erl  czmq_poller.erl  czmq_reloader.erl
czmq_test.erl  erlzmq_benchmark.erl  ezmq_benchmark.erl  zmq_gen_benchmark.erl
58, 58  350, 408  85, 493  96, 589
324, 913  62, 975  69, 1044  109, 1153
</pre>