---
###e2_opt [options] ` how to transform a source into a graphviz in 3 steps ` 

---
#####5 apply material in s3 and s4 and using graphviz to generate png 
<pre>

</pre>
element set1
dict:f/2 dict:f/2 dict:n/0 dict:s/3
erlang:f_i/2 erlang:i_s/1 erlang:m/2
lists:f/3 lists:kf/3
re:c/1 re:r/3

element set2
a_c/3#p2  a_c_o/2#p14 a_def/2  a_m/2  a_o/3  a_vd/2#p2
c_c/1  c_c/2  c_e/2#p2  c_p/1  c_p/2#p2 c_r/2#p4  c_s/1  c_t/2#p12 c_v/1  c_v/2  f_c/2  
i_c/1  i_c/2#p4  i_i_v/3#p2  i_o/2 
v/2 v/3  vd/2  vd/3#p3  v_o/2#p2

</pre>

---
#####4
<pre>
%%cat e2_opt* | sed '/^%/d'|grep "\:"|nl |less [cp notepad and edit the file _mfun]
%%ll=$(cat  _mfun| cut  -c 13- | sort|nl )
dict:f/2 dict:f/2 dict:n/0 dict:s/3
erlang:f_i/2 erlang:i_s/1 erlang:m/2
lists:f/3 lists:kf/3
re:c/1 re:r/3
===================================
1 dict:fetch(Name, Opts) 
{2 dict:find(Name, Opts) 3 dict:find(Name, Opts) 4 dict:find(Name, Opts) 5 dict:find(Val, Imp) 6 dict:find(Value, Implicit)} 
{7 dict:new() 8 dict:new()} 
{9 dict:store(Name, Default, Opts) 10 dict:store(Name, Value, Opts) 11 dict:store(Val, Name, Imp)}

12 erlang:fun_info(F, arity) 
13 erlang:iolist_size(Val) 14 lists:member(Val, Values) 
15 lists:foldl(fun apply_default/2, Opts0, Constraints). 16 lists:keyfind(Name, 1, Constraints) 

17 re:compile(Pattern) 18 re:run(Val, Regex, [{capture, none}])
</pre>
---
#####3
<pre>
%%=======================================================
%%[cp below to _f]
%%ll=$(cat _f);for lll in $ll; do echo $lll;done [will print out one item \n]
=======================================================
a_c/3#p2  a_c_o/2#p14 a_def/2  a_m/2  a_o/3  a_vd/2#p2
c_c/1  c_c/2  c_e/2#p2  c_p/1  c_p/2#p2 c_r/2#p4  c_s/1  c_t/2#p12 c_v/1  c_v/2  f_c/2  
i_c/1  i_c/2#p4  i_i_v/3#p2  i_o/2 
v/2 v/3  vd/2  vd/3#p3  v_o/2#p2

%%=====================================================
%% nano _number [cp step2]
%% ll=$(cat _*| sed  '/   /d ; /^\t/d  ;/%%/d' | sort  | nl )
%% echo $ll
%%=====================================================
1 a_c/3#p2[.l.>H|T] 2 a_c_o/2#p14[.l.>.l>t> T>mn>mx p>vd>opt opt>def>imp N>O] 3 a_def/2 4 a_m/2 5 a_o/3 
6 a_vd/2#p2[u>V] 7 c_c/1 8 c_c/2 9 c_e/2#p2[u>V] 10 c_p/1 
11 c_p/2#p2[u>R] 12 c_r/2#p4[u+u>u+Mx>Mn+u>_] 13 c_s/1 14 c_t/2#p12[u>i>f> ns>bl> l>a>b> f>io>_] 15 c_v/1 .f 
16 c_v/2 17 f_c/2 18 i_c/1 19 i_c/2#p4 20 i_i_v/3#p2[.l.>H|T] 
21 i_o/2 22 v/2 23 v/3 24 vd/2 25 vd/3#p3[.l.>H|T>MO] 
26 v_o/2#p2[.t2/N+V>O]
</pre>

---
#####2
<pre>
%%========================================================
%%cat e2_opt.erl|grep  "-"|grep ">"|sed  '/   /d'|nl|less
%%nl e2_opt.erl 226 line exlude empty lines so wc -l 269
%%try graphviz to drawn the relation chart automatically
%%cat _*| sed  '/   /d ; /^\t/d  ;/%%/d' |nl  |less
%%========================================================
vd/2
        validate(Options, Schema) ->
vd/3#p3[.l.>H|T>MO]
        validate([], #schema{}=Schema, Opts0) ->
        validate([Opt|Rest], #schema{}=Schema, Opts0) ->
        validate(MoreOptions, Schema, Opts0) ->
v/2
        value(Name, Opts) ->
v/3
        value(Name, Opts, Default) ->
c_s/1
        compile_schema(Schema) ->
c_c/1
        compile_constraint(Name) when is_atom(Name) ->
c_c/2  
        compile_constraint({Name, Opts}) ->
i_c/1
        index_implicit(Constraints) ->
i_c/2#p4		
        index_implicit([], Imp) -> Imp;
        index_implicit([{_, #constraint{implicit=false}}|Rest], Imp) ->
        index_implicit([{Name, #constraint{implicit=true, values=undefined}}|_], _) ->
        index_implicit([{Name, #constraint{implicit=true, values=Vals}}|Rest], Imp) ->
i_i_v/3#p2[.l.>H|T]
        index_implicit_vals(_, [], Imp) -> Imp;
        index_implicit_vals(Name, [Val|Rest], Imp) ->
a_c_o/2#p14[.l.>.l>t> T>mn>mx p>vd>opt opt>def>imp N>O]
    17  apply_constraint_options([], C) -> C;
    18  apply_constraint_options([{values, Values}|Rest], C) when is_list(Values) ->
    19  apply_constraint_options([{type, Type}|Rest], C) when ?is_type(Type) ->
    20  apply_constraint_options([Type|Rest], C) when ?is_type(Type) ->
    21  apply_constraint_options([{min, Min}|Rest], C) ->
    22  apply_constraint_options([{max, Max}|Rest], C) ->
    23  apply_constraint_options([{pattern, Pattern}|Rest], C) ->
    24  apply_constraint_options([{validate, F}|Rest], C) when is_function(F) ->
    25  apply_constraint_options([optional|Rest], C) ->
	26  apply_constraint_options([{optional, B}|Rest], C) when is_boolean(B) ->
    27  apply_constraint_options([{default, Default}|Rest], C) ->
    28  apply_constraint_options([implicit|Rest], C) ->
    29  apply_constraint_options([{Name, _}|_], _) ->
    30  apply_constraint_options([Other|_], _) ->
c_p/1
    31  compile_pattern(Pattern) ->
c_v/1 .f
    32  check_validate(F) ->
a_o/3
    33  apply_opt(Opt, Schema, Opts) ->
v_o/2#p2[.t2/N+V>O]
    34  validate_opt({Name, Value}, Schema) ->
    35  validate_opt(Option, Schema) ->
f_c/2 
    36  find_constraint(Name, #schema{constraints=Constraints}) ->
i_o/2
    37  implicit_option(Value, #schema{implicit=Implicit}) ->
c_v/2
    38  check_value(Val, Constraint) ->
a_c/3#p2[.l.>H|T]
    39  apply_checks(_Val, _Constraint, []) -> ok;
    40  apply_checks(Val, Constraint, [Check|Rest]) ->
c_e/2#p2[u>V]
    41  check_enum(_Val, #constraint{values=undefined}) -> ok;
    42  check_enum(Val, #constraint{values=Values}) ->
c_t/2#p12[u>i>f> ns>bl> l>a>b> f>io>_]
    43  check_type(_Val, #constraint{type=undefined}) -> ok;
    44  check_type(Val, #constraint{type=int}) when is_integer(Val) -> ok;
    45  check_type(Val, #constraint{type=float}) when is_float(Val) -> ok;
    46  check_type(Val, #constraint{type=number}) when is_number(Val) -> ok;
    47  check_type(Val, #constraint{type=string}) ->
    48  check_type(Val, #constraint{type=boolean}) when is_boolean(Val) -> ok;
    49  check_type(Val, #constraint{type=list}) when is_list(Val) -> ok;
    50  check_type(Val, #constraint{type=atom}) when is_atom(Val) -> ok;
	51  check_type(Val, #constraint{type=binary}) when is_binary(Val) -> ok;
    52  check_type(Val, #constraint{type=function}) when is_function(Val) -> ok;
    53  check_type(Val, #constraint{type=iolist}) ->
    54  check_type(_, _) -> error.
c_r/2#p4[u+u>u+Mx>Mn+u>_]
    55  check_range(_Val, #constraint{min=undefined, max=undefined}) -> ok;
    56  check_range(Val, #constraint{min=undefined, max=Max}) when Val =< Max -> ok;
    57  check_range(Val, #constraint{min=Min, max=undefined}) when Val >= Min -> ok;
    58  check_range(_, _) -> error.
c_p/2#p2[u>R]
    59  check_pattern(_Val, #constraint{pattern=undefined}) -> ok;
    60  check_pattern(Val, #constraint{pattern=Regex}) ->
a_vd/2#p2[u>V]
    61  apply_validate(_Val, #constraint{validate=undefined}) -> ok;
    62  apply_validate(Val, #constraint{validate=Validate}) ->
a_m/2
    63  apply_missing(#schema{constraints=Constraints}, Opts0) ->
a_def/2
    64  apply_default({Name, #constraint{default=Default, optional=Optional}}, Opts) ->
<pre>

---
#####1
<pre>
%% ===================================================================
%% @author Garrett Smith <g@rre.tt>
%% @copyright 2011-2016 Garrett Smith
%%
%% @doc e2 option validation utility.
%%
%% For example in how this facility can be used to validate options
%% lists, see [https://github.com/gar1t/e2/blob/master/test/e2_opt_tests.erl
%% test/e2_opt_tests.erl].
%% @end
%% ===================================================================

-module(e2_opt).
-export([validate/2, validate/3, value/2, value/3]).

-define(NO_DEFAULT, '$e2_opt_nodefault').	%N_D, .a/'$e2_opt_nodefault' 

-record(schema, {implicit, constraints}).   %schema, .t2/i+c
-record(constraint,							%constrain, .t9/v+t+mn +mx+pt+vd+i+o+d
        {values,
         type,
         min,
         max,
         pattern,
         validate,
         implicit=false,
         optional=false,
         default=?NO_DEFAULT}).

-define(is_type(T), (T == int orelse        %f/1 T::10 types verify
                     T == float orelse
                     T == string orelse
                     T == number orelse
                     T == atom orelse
                     T == list orelse
                     T == boolean orelse
                     T == binary orelse
                     T == iolist orelse
                     T == function)).

%%%===================================================================
%%% API
%%%===================================================================

validate(Options, Schema) ->								%vd/2 O+S
    validate(Options, compile_schema(Schema), dict:new()).	%vd/3 O+f/1#c_s/1 S+f/0#dict:n/0

validate([], #schema{}=Schema, Opts0) ->
    apply_missing(Schema, Opts0);
validate([Opt|Rest], #schema{}=Schema, Opts0) ->
    validate(Rest, Schema, apply_opt(Opt, Schema, Opts0));	%a_o/3
validate(MoreOptions, Schema, Opts0) ->
    validate(MoreOptions, compile_schema(Schema), Opts0).

value(Name, Opts) ->
    dict:fetch(Name, Opts).

value(Name, Opts, Default) ->
    case dict:find(Name, Opts) of
        {ok, Value} -> Value;
        error -> Default
    end.

compile_schema(Schema) ->				%c_s/1 S
    Constraints = [compile_constraint(C) || C <- Schema], 		%c_c/1
    #schema{implicit=index_implicit(Constraints), constraints=Constraints}. %.r/schema i_i/1

%%%===================================================================
%%% Internal functions
%%%===================================================================

compile_constraint(Name) when is_atom(Name) ->				%c_c/1:p2 N/.a  *i_a/1
    {Name, #constraint{}};
compile_constraint({Name, Opts}) ->							%c_c/1 .t2/N+O
    {Name, apply_constraint_options(Opts, #constraint{})}.  %a_c_o/2 O+.r/constrain

index_implicit(Constraints) ->								%i_i/1 C
    index_implicit(Constraints, dict:new()).				%i_i/2 C+f/0#dict:n/0

index_implicit([], Imp) -> Imp;									%i_i/2#p4 .l+I [.l.>i=f>i=t,v=u>i=t,v=V]
index_implicit([{_, #constraint{implicit=false}}|Rest], Imp) ->	
    index_implicit(Rest, Imp);									%@
index_implicit([{Name, #constraint{implicit=true, values=undefined}}|_], _) ->
    error({values_required, Name});								%e/1
index_implicit([{Name, #constraint{implicit=true, values=Vals}}|Rest], Imp) ->
    index_implicit(Rest, index_implicit_vals(Name, Vals, Imp)).	%@ + i_i_v/3

index_implicit_vals(_, [], Imp) -> Imp;							%i_i_v/3#p2 [.l.[base]>H/T]
index_implicit_vals(Name, [Val|Rest], Imp) ->					
    case dict:find(Val, Imp) of									%dict:f/2#c2 V+I [.t2>.a]
        {ok, _} -> error({duplicate_implicit_value, Val});		%e/1 .t2/d_i_v+V
        error -> index_implicit_vals(Name, Rest, dict:store(Val, Name, Imp)) %@+f/3#dict:s/3 V+N+I
    end.

-define(constraint_val(Field, Val, C), C#constraint{Field=Val}). %.m3=.r/constrain

apply_constraint_options([], C) -> C;											%a_c_o/2#p14
    %[.l.>.l>tx2>mn>mx >pt>vd>optx2>def>imp .t/N>O]
apply_constraint_options([{values, Values}|Rest], C) when is_list(Values) ->
    apply_constraint_options(Rest, ?constraint_val(values, Values, C));			%@ [C']

apply_constraint_options([{type, Type}|Rest], C) when ?is_type(Type) ->
    apply_constraint_options(Rest, ?constraint_val(type, Type, C));				%@ [C']
apply_constraint_options([Type|Rest], C) when ?is_type(Type) ->
    apply_constraint_options(Rest, ?constraint_val(type, Type, C));				%@ [C']

apply_constraint_options([{min, Min}|Rest], C) ->
    apply_constraint_options(Rest, ?constraint_val(min, Min, C));				%@
apply_constraint_options([{max, Max}|Rest], C) ->
    apply_constraint_options(Rest, ?constraint_val(max, Max, C));				%@
	
apply_constraint_options([{pattern, Pattern}|Rest], C) ->
    apply_constraint_options(
      Rest, ?constraint_val(pattern, compile_pattern(Pattern), C));				%@ f/1#c_P/1
apply_constraint_options([{validate, F}|Rest], C) when is_function(F) ->
    apply_constraint_options(
      Rest, ?constraint_val(validate, check_validate(F), C));					%@ c_v/1 .f
apply_constraint_options([optional|Rest], C) ->
    apply_constraint_options(Rest, ?constraint_val(optional, true, C));			%@
	
apply_constraint_options([{optional, B}|Rest], C) when is_boolean(B) ->			%@
    apply_constraint_options(Rest, ?constraint_val(optional, B, C));
apply_constraint_options([{default, Default}|Rest], C) ->
    apply_constraint_options(Rest, ?constraint_val(default, Default, C));		%@
apply_constraint_options([implicit|Rest], C) ->
    apply_constraint_options(Rest, ?constraint_val(implicit, true, C));			%@

apply_constraint_options([{Name, _}|_], _) ->
    error({badarg, Name});														%
apply_constraint_options([Other|_], _) ->
    error({badarg, Other}).

compile_pattern(Pattern) ->								%c_p/1
    case re:compile(Pattern) of   						%re:c/1#c2 [.t2/o>.t2/e]
        {ok, Re} -> Re;
        {error, _} -> error({badarg, pattern})			%e/1 .t2/b+pattern
    end.

check_validate(F) ->									%c_v/1 .f
    case erlang:fun_info(F, arity) of					%erlang:f_i/2#c2[.t2/a+.n/1 > .t2/a+_] .f+.a/arity
        {arity, 1} -> F;
        {arity, _} -> error({badarg, validate})
    end.

apply_opt(Opt, Schema, Opts) ->							%a_o/3 O+S+Os
    {Name, Value} = validate_opt(Opt, Schema),  		%v_o/2 O+S
    case dict:find(Name, Opts) of
        {ok, _} -> error({duplicate, Name});
        error -> dict:store(Name, Value, Opts)
    end.

validate_opt({Name, Value}, Schema) ->					%v_o/2#p2[.t2/N+V+S > O+S]
    case find_constraint(Name, Schema) of				%f_C/2#c2[.t2/o+C > .a/e]
        {ok, Constraint} ->
            case check_value(Value, Constraint) of   	%c_v/2#c2 [.a/ok > .a/e]
                ok -> {Name, Value};
                error -> error({badarg, Name})			%e/1 .t2/b+N
            end;
        error -> error({badarg, Name})					%e/1 .t2/b+N
    end;
validate_opt(Option, Schema) ->
    case implicit_option(Option, Schema) of				%i_o/2#c2[.t2/.a/ok+N>.a/e] O+S
        {ok, Name} -> {Name, Option};
        error ->
            validate_opt({Option, true}, Schema)		%@
    end.

find_constraint(Name, #schema{constraints=Constraints}) ->	%f_c/2 N+.r/schema
    case lists:keyfind(Name, 1, Constraints) of				%f/3#list:kf/3#c2[.t2/N+C>.a/f] N+.n/a+C/.r
        {Name, Constraint} -> {ok, Constraint};				
        false -> error
    end.

implicit_option(Value, #schema{implicit=Implicit}) ->	%i_o/2 V+.r/schema
    case dict:find(Value, Implicit) of					%f/2#dict:f/2#c2[.t2/.a/o+N>.a/e]
        {ok, Name} -> {ok, Name};
        error -> error
    end.

check_value(Val, Constraint) ->				%c_v/2#p2 V+C
    apply_checks(Val, Constraint,			%a_c/3 V+C+.l5
                 [fun check_enum/2,			%f/2#c_e/2
                  fun check_type/2,			%f/2#c_t/2
                  fun check_range/2,		%f/2#c_r/2
                  fun check_pattern/2,		%f/2#c_p/2
                  fun apply_validate/2]).	%f/2#c_v/2	

apply_checks(_Val, _Constraint, []) -> ok;			%a_c/3#p2[.l.>H|T]
apply_checks(Val, Constraint, [Check|Rest]) ->     
    case Check(Val, Constraint) of					%f/2//Check#c2[o>e]
        ok -> apply_checks(Val, Constraint, Rest);  %@
        error -> error
    end.

check_enum(_Val, #constraint{values=undefined}) -> ok; 	%c_e/2#p2[u>V] V+r/constrain
check_enum(Val, #constraint{values=Values}) ->			
    case lists:member(Val, Values) of					%f/2#lists:m/2#c2[t>f] V+Vs
        true -> ok;
        false -> error
    end.

-define(is_iolist(T),									%?i_io/1 T
        try erlang:iolist_size(Val) of					%f/1#lists:i_s/1#t[_>e:b] V
            _ -> true
        catch
            error:badarg -> false
        end).

check_type(_Val, #constraint{type=undefined}) -> ok;					%c_t/2#p12
 %[u>i>f>>n>s b>l>a>b>f io>_ ]
check_type(Val, #constraint{type=int}) when is_integer(Val) -> ok;
check_type(Val, #constraint{type=float}) when is_float(Val) -> ok;
check_type(Val, #constraint{type=number}) when is_number(Val) -> ok;
check_type(Val, #constraint{type=string}) ->
    case ?is_iolist(Val) of												%?i_o/1
        true -> ok;
        false -> error
    end;
check_type(Val, #constraint{type=boolean}) when is_boolean(Val) -> ok;
check_type(Val, #constraint{type=list}) when is_list(Val) -> ok;
check_type(Val, #constraint{type=atom}) when is_atom(Val) -> ok;
check_type(Val, #constraint{type=binary}) when is_binary(Val) -> ok;
check_type(Val, #constraint{type=function}) when is_function(Val) -> ok;
check_type(Val, #constraint{type=iolist}) ->
    try erlang:iolist_size(Val) of										%erlang:i_s/1#tc[_>e:b] V
        _ -> ok
    catch
        error:badarg -> error
    end;
check_type(_, _) -> error.

check_range(_Val, #constraint{min=undefined, max=undefined}) -> ok; %c_r/2#p5[u,u>u,Mx>Mn,u>Mn,Mx>_,_]
check_range(Val, #constraint{min=undefined, max=Max}) when Val =< Max -> ok;
check_range(Val, #constraint{min=Min, max=undefined}) when Val >= Min -> ok;
check_range(Val, #constraint{min=Min, max=Max}) when Val =< Max,
                                                     Val >= Min-> ok;
check_range(_, _) -> error.

check_pattern(_Val, #constraint{pattern=undefined}) -> ok; 		%c_p/2#p2[u>R]
check_pattern(Val, #constraint{pattern=Regex}) ->
    case re:run(Val, Regex, [{capture, none}]) of				%f/3#re:r/3#c2[m>n] V,R,.l/.t2
        match -> ok;
        nomatch -> error
    end.

apply_validate(_Val, #constraint{validate=undefined}) -> ok;	%a_vd/2#p2[u>V]
apply_validate(Val, #constraint{validate=Validate}) ->	
    case Validate(Val) of										%Vd/1#c3[ok>error>O]
        ok -> ok;
        error -> error;
        Other -> error({validate_result, Other})
    end.

apply_missing(#schema{constraints=Constraints}, Opts0) ->		%a_m/2 .r/schema+O0
    lists:foldl(fun apply_default/2, Opts0, Constraints).		%f/2#lists:f/3 .f/a_f/2+O0+C

apply_default({Name, #constraint{default=Default, optional=Optional}}, Opts) ->	%a_p/2 .t2/N+.r/con+Os
    case dict:find(Name, Opts) of								%f/2#dict:f/2#c2[.t2>.a/e] N+Os
        {ok, _} -> Opts;
        error ->
            case Default of										%Def[?NO>_]
                ?NO_DEFAULT ->
                    case Optional of							%Opt[t>f]
                        true -> Opts;
                        false -> error({required, Name})		%e/1
                    end;
                _ -> dict:store(Name, Default, Opts)			%f/3#dict:s/3 N+D+O
            end
    end.
</pre>