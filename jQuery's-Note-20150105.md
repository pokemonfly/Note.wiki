使用版本jquery-2.1.3  
因为是顺着代码从上往下看的，行号就不记了。  
列下感受和要点：  
  1 对函数的参数的处理很详细。因为js的参数可以传也可以不传，对于参数的数目也不是  固定的。函数中好多地方都对参数进行判断。
	
			makeArray: function( arr, results ) {
				var ret = results || [];
				if ( arr != null ) {
  2 虽然jQuery本身是个库，但它内部的方法却不是滥用自己的函数。能用系统自带的函数  解决的就不用自己拓展过的函数。比如typeof arr === "string" 而不是自己的type函数。  
  3 对全局变量的影响很小。window下面留的变量只有jQuery和$。因为本身都用括号包围，  使用立即函数加载的。
	
		window.jQuery = window.$ = jQuery;
  4 有的函数看了原码才知道原来的理解（用法）有多浅  
  5 想用链式写法，就需要弄清楚每一步的返回值。（为什么要用链式呢？因为结果有缓存，速度要快）  
  6 使用this的时候一定要注意当前的上下文。  
  7 使用属性的时候务必确定对象不为空。比如nodeType之类的dom属性。 
  8 jQuery真的把js的面向函数发挥到了极致。变量和函数声明的地方和使用的地方不在一处。好些地方不容易理解。**以后还需要反复再研究几次。**  
以下为笔记正文： 
基本函数  
* fn就是jQuery的原型，构造器指向jQuery
    
	    jQuery.fn = jQuery.prototype = {
	    // The current version of jQuery being used
	    jquery: version,
	    constructor: jQuery,
	    ...
	    }

  jQuery对象创建的时候就是执行fn的方法返回的新对象
    
        jQuery = function( selector, context ) {
    		return new jQuery.fn.init( selector, context );
        },
* 类型转换数组
    
        toArray: function() {
            return slice.call( this );
        },
  比如
    
        [].slice.call("asdf")
  返回的是
    
        ["a", "s", "d", "f"]
* trim用的正则
    
        rtrim = /^[\s\uFEFF\xA0]+|[\s\uFEFF\xA0]+$/g,

* 非常基础的get方法，num参数可以传负数,然后处理是否为负，这种做法出现过很多次。
    
	    get: function( num ) {
	    	return num != null ?

	    		// Return just the one element from the set
	    		( num < 0 ? this[ num + this.length ] : this[ num ] ) :

	    		// Return all the elements in a clean array
	    		slice.call( this );
	    },
  比如eq方法，取指定位置的元素，参数也可以为负值。
    
	    eq: function( i ) {
	    	var len = this.length,
	    		j = +i + ( i < 0 ? len : 0 );
	    	return this.pushStack( j >= 0 && j < len ? [ this[j] ] : [] );
	    },
* end方法，主要用于结束链式写法
    
	    end: function() {
	    	return this.prevObject || this.constructor(null);
	    },
 参考代码，给2个地方设置颜色，好处是不用再声明变量。最后一个end不是必须的，只是为了可读性。
	
	    $( "ul.first" )
	      .find( ".foo" )
	        .css( "background-color", "red" )
	      .end()
	      .find( ".bar" )
	        .css( "background-color", "green" )
	      .end();
* 合并对象，也可以继承对象，重写对象属性。第一个参数可以是布尔型，判断是否深度拷贝。
  只有object和function可以继承，深度拷贝只有array和object
  这段扒下来，以后可以自己给自己的工具类继承用。
	
	    jQuery.extend = jQuery.fn.extend = function() {
	    	var options, name, src, copy, copyIsArray, clone,
	    		target = arguments[0] || {},
	    		i = 1,
	    		length = arguments.length,
	    		deep = false;

	    	// Handle a deep copy situation
	    	if ( typeof target === "boolean" ) {
	    		deep = target;

	    		// Skip the boolean and the target
	    		target = arguments[ i ] || {};
	    		i++;
	    	}

	    	// Handle case when target is a string or something (possible in deep copy)
	    	if ( typeof target !== "object" && !jQuery.isFunction(target) ) {
	    		target = {};
	    	}

	    	// Extend jQuery itself if only one argument is passed
	    	if ( i === length ) {
	    		target = this;
	    		i--;
	    	}

	    	for ( ; i < length; i++ ) {
	    		// Only deal with non-null/undefined values
	    		if ( (options = arguments[ i ]) != null ) {
	    			// Extend the base object
	    			for ( name in options ) {
	    				src = target[ name ];
	    				copy = options[ name ];

	    				// Prevent never-ending loop
	    				if ( target === copy ) {
	    					continue;
	    				}

	    				// Recurse if we're merging plain objects or arrays
	    				if ( deep && copy && ( jQuery.isPlainObject(copy) || (copyIsArray = jQuery.isArray(copy)) ) ) {
	    					if ( copyIsArray ) {
	    						copyIsArray = false;
	    						clone = src && jQuery.isArray(src) ? src : [];

	    					} else {
	    						clone = src && jQuery.isPlainObject(src) ? src : {};
	    					}

	    					// Never move original objects, clone them
	    					target[ name ] = jQuery.extend( deep, clone, copy );

	    				// Don't bring in undefined values
	    				} else if ( copy !== undefined ) {
	    					target[ name ] = copy;
	    				}
	    			}
	    		}
	    	}

	    	// Return the modified object
	    	return target;
	    };
* 下面是继承来的属性  
  expando 有些基于jQuery的插件用，主要还是和cache一起用 [参考](http://blog.rx836.tw/blog/jquery-data-cache/)
	
		jQuery.extend({
			// Unique for each copy of jQuery on the page
			expando: "jQuery" + ( version + Math.random() ).replace( /\D/g, "" ),
*  一个空函数 $.noop 传参数用的，*偷懒用*
	
		noop: function() {},
* 判断是否为window，敢情window对象里有关叫window的属性就是指向自己的指针，囧
	
		isWindow: function( obj ) {
			return obj != null && obj === obj.window;
		},
* 判断数字，这个看的是最新的版本，修正了老版本的一个问题。
	
		isNumeric: function( obj ) {
			// parseFloat NaNs numeric-cast false positives (null|true|false|"")
			// ...but misinterprets leading-number strings, particularly hex literals ("0x...")
			// subtraction forces infinities to NaN
			// adding 1 corrects loss of precision from parseFloat (#15100)
			return !jQuery.isArray( obj ) && (obj - parseFloat( obj ) + 1) >= 0;
		},
  比如老版本里输入
	
		$.isNumeric([0])
  结果是true，只有一个数字的数组是会被自动转型的。原先的写法  
  PS:isFinite判断了是否为极限值(Number.MAX_VALUE)。
	
		function (e){return!isNaN(parseFloat(e))&&isFinite(e)}
* type函数扩展了typeof，做法是使用了一个叫class2type的哈希表({})。然后用对象的toString去检索这个表。一些不是基本对象的东西也出现了：比如Array Date RegExp
	
		type: function( obj ) {
			if ( obj == null ) {
				return obj + "";
			}
			// Support: Android<4.0, iOS<6 (functionish RegExp)
			return typeof obj === "object" || typeof obj === "function" ?
				class2type[ toString.call(obj) ] || "object" :
				typeof obj;
		}
		jQuery.each("Boolean Number String Function Array Date RegExp Object Error".split(" "), function(i, name) {
			class2type[ "[object " + name + "]" ] = name.toLowerCase();
		});
* globalEval函数针对use strict做了判断。做法是在head部加节点，执行完删掉。普通的code就直接eval了
	
		if ( code.indexOf("use strict") === 1 ) {
			script = document.createElement("script");
			script.text = code;
			document.head.appendChild( script ).parentNode.removeChild( script );
		} else {
			indirect( code );
		}
* nodeName函数。返回的是布尔值。开始不理解有什么用，调查了才知道就是为了兼容浏览器。不同的浏览器的naodeName的大小写不一致。
	
		nodeName: function( elem, name ) {
			return elem.nodeName && elem.nodeName.toLowerCase() === name.toLowerCase();
		},
* each函数。each函数的回调可以传2种参数。一种是把循环的次数作为第一个参数，对象本身作为第二个参数。另一种是each里面的args参数。
	
		each: function( obj, callback, args ) {
			//.............
		if ( args ) {  
			//.............
			for ( ; i < length; i++ ) {
				value = callback.apply( obj[ i ], args );
			//.............
		} else {
			//.............
			for ( ; i < length; i++ ) {
				value = callback.call( obj[ i ], i, obj[ i ] );
			//.............
		}
* merge函数。本身类似于concat。看api说明可以用来拷贝array。如果参数传入object会有奇怪的现象。（stackoverflow上也有人疑惑）拷贝方式：
	
		var newArray = $.merge([], oldArray);
复制array也可以用[].concat来做嘛，不理解这个函数有什么用。
也许是用来处理{0:"xx",1:"yy",length:2}这种类似于array的对象？
	
		$.merge({0:"xx",1:"yy",length:2},{0:"xx",1:"yy",length:2});
		返回:Object {0: "xx", 1: "yy", 2: "xx", 3: "yy", length: 4}
* grep函数。用于array的过滤，返回的是个新array。
* map函数，和each函数类似。区别是each返回值是第一个参数，map是回调的返回值。
* guid变量，一个全局的计数器。
* proxy函数，返回的是指定函数修改context后的函数。加事件的时候有用。本质上就是一个apply关键字。看起来更简洁。
* 一种id的生成方式。 1 * 是必须的
	
		expando = "sizzle" + 1 * new Date(),  // "sizzle1420794083377"
		"sizzle" + new Date()    //  "sizzleFri Jan 09 2015 18:01:45 GMT+0900 (東京 (標準時))"
  此处用Date.now()也是可以的。一样可以输出数字  

Sizzle是jQuery里面比较大的一块代码，占了四分之一的篇幅。是一个CSS Selector。等价于jQuery.find  
* 原生的[].indexof在查找index比较低的元素时速度很慢。[参考](http://jsperf.com/thor-indexof-vs-for/5)  还是用这个比较好。
	
		indexOf = function( list, elem ) {
			var i = 0,
				len = list.length;
			for ( ; i < len; i++ ) {
				if ( list[i] === elem ) {
					return i;
				}
			}
			return -1;
		},
* Selector检索的顺序：  
  #ID  直接使用getElementById   
  TAG  getElementsByTagName   
  .CLASS  getElementsByClassName  
   复杂的其他格式    querySelectorAll  或依据关键字创建的函数
  结论：所以优先使用前3种，指定context效率更高  
* createCache 利用闭包做的一个类似于map的缓存（为什么是缓存呢，因为它限定了一个变量Expr.cacheLength，只能放50个元素。代码贴出来：  
	
		function createCache() {
			var keys = [];
			function cache( key, value ) {
				if ( keys.push( key + " " ) > Expr.cacheLength ) {
					// Only keep the most recent entries
					delete cache[ keys.shift() ];
				}
				return (cache[ key + " " ] = value);
			}
			return cache;
		}	  
  可以发现，数据本身是放在cache这个函数对象下。使用的时候 cache[ key + " " ] 读取内容，cache(key,value)来放入内容。keys顾名思义就是存放key的数组，不保存内容，只用来控制cache内容的数量。用 + " " 的写法，只是为了转型吧，读取的时候感觉不是很方便。  
* assert是一个测试用的函数，创建一个div，测试目标方法。然后强制返回boolean。
里面提到了ie的一个问题。如果在函数内创建了dom节点的引用（比如使用了createElement），最后要手动把引用设置为null来释放内存。 
* 一种简洁写法   cur = b && a ,实际上等价于
	
		if ( b == true ) { 
			cur = a; 
		} else { 
			cur = b; 
		}
* Selector有不少私有函数。注释不全，调用的位置也比较乱，没看懂用处。*日后再研究。*   
* 跳到2672行了。
* find函数 过滤器 如果参数是string，就是当作作表达式处理，实质就是filter函数去过滤。如果参数是jQuery对象，调用的是unique函数。 
* jQuery对象的初始化：$(selector, context)  
1 表达式如果为空，返回this  // 执行返回的结果是[]，watch里显示m.fn.init[0]。应该是一个有jQuery原型的空对象，与new $ 返回的东西一样。  
2 表达式是string 。有多种。  
  如果是html类型的，转换为数组。 比如$("<br/>")[0].nodeType = 1。内部机制是调用parseHTML转换成dom对象。注意的是可以把context的属性和方法都复制过来。  
  如果是#id类型， 直接document.getElementById，然后this[0] = elem; 转化为jQuery对象返回。果然是对id类型进行优化了。  
  如果是其他的表达式就调用find函数  
3 如果参数是dom类型，直接封装为jQuery对象
4 如果参数是函数类型，则是在document加载完成时执行该函数
5 如果是其他类型的话， 返回jQuery.makeArray( selector, this )。就是把原对象与jQuery对象合并，变成一个jQuery对象  
* jQuery对象转化为普通的dom对象的方法是使用[0]  
	
		context = context instanceof jQuery ? context[0] : context;
2874