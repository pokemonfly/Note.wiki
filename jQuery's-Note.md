* fn就是jQuery的原型，构造器指向jQuery
    
        jQuery.fn = jQuery.prototype
        constructor: jQuery,
  jQuery对象创建的时候就是执行fn的方法返回的新对象
    
        jQuery = function( selector, context ) {
		return new jQuery.fn.init( selector, context );
        },
* 转换数组
    
        toArray: function() {
            return slice.call( this );
        },
  比如
    
        [].slice.call("asdf")
  返回的是
    
        ["a", "s", "d", "f"]
* trim用正则
    
        rtrim = /^[\s\uFEFF\xA0]+|[\s\uFEFF\xA0]+$/g,