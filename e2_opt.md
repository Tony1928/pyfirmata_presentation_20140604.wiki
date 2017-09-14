---
###e2_opt [options] ` how to transform a source into a graphviz in 3 steps ` 

---
#####3
<pre>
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

</pre>