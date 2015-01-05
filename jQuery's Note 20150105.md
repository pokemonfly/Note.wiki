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
  结果是true，只有一个数字的数组是会被自动转型的。原先的写法，isFinite判断了是否为极限值(Number.MAX_VALUE)。
	
		function (e){return!isNaN(parseFloat(e))&&isFinite(e)}