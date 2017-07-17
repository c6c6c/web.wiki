//prop对象中的属性取决于 调用组件的时候制定了哪些属性，就是props对象的属性和调用组件的属性是一一对应的
//this.prop.children拿到组件在被调用时的子节点，当有多个子节点是，拿到的是数组
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title></title>
    <script src="js/react.js"></script>
    <script src="js/react-dom.js"></script>
    <script src="js/browser.min.js"></script>
</head>
<body>
<div id="example"></div>
<script type="text/babel">
        var MyList=React.createClass({
            render:function(){
                return <ul>
                    {
                        React.Children.map(
                            this.props.children,
                            function(child){
                                return child
                            }
                        )
                    }
                </ul>
            }
        });
        ReactDOM.render(
            <MyList>
                <li>text1</li>
                <li>text2</li>
                <li>text3</li>
            </MyList>,
            document.getElementById('example')
        )
    
</script>
</body>
</html>