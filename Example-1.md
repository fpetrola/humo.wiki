``` CartoCSS
[te{[t}mp]{emp]}
[exec]{[temp]}

#class{new}
#method{[do][llar]<*>instance:name.}
#field{[do][llar]<*>instance:name.}
#this.{[do][llar]<*>instance:name.}
#var{<***>}
#previous-value-of{<****>}
#parameter{<*>}
#new{<***>new}
#call{<**>}
<process-result>{<**>}
#finish-class-building{<**> instance:name{<***>instance:name}}

<**{<*}
<*>{$}
[dollar]{$}
[do]{[do}
[llar]{llar]}

10[_x_]20{200}
30[_x_]40{1200}
[_x{[_}
_]{x_]}

#class Rectangle
{
	#method getArea
	{
		[exec]{#var p1{#this.width}}
		[exec]{#var p2{#this.length}}
		[exec]{#var instance:name{mult1}}
		[exec]{#new Multiplier}
		[exec]{#call mult1.multiply}
		[exec]{#var area:result{<process-result>multiply:result}}
	}

	#field width {#parameter width}
	#field length {#parameter length}
	
	#finish-class-building
}

#class Multiplier
{
	#method multiply
	{
		[exec]{#var first{#this.firstValue}}
		[exec]{#var second{#this.secondValue}}
		[exec]{#var combined{$first [_x_] $second}}
		[exec]{#var multiply:result{$combined}}
		
		[exec]{#var first{#previous-value-of first}}
		[exec]{#var second{#previous-value-of second}}
		[exec]{#var combined{#previous-value-of combined}}
	}

	#field firstValue {#parameter p1}
	#field secondValue {#parameter p2}
	
	#finish-class-building
}


#class Main
{
	#method execute
	{
		[exec]{#this.m1}
		[exec]{#this.m2}
	}

	#method m1
	{
		[exec]{#var width{10}}
		[exec]{#var length{20}}
		[exec]{#var instance:name{rect1}}
		[exec]{#new Rectangle}
		[exec]{#call rect1.getArea}
		[exec]{$area:result}
	}

	#method m2
	{
		[exec]{#var width{30}}
		[exec]{#var length{40}}
		[exec]{#var instance:name{rect2}}
		[exec]{#new Rectangle}
		[exec]{#call rect2.getArea}
		[exec]{$area:result}
	}

	#finish-class-building
}

[temp]
{
	[exec]{$instance:name{main1}}
	[exec]{new Main}
	[exec]{$main1.execute}
}
```