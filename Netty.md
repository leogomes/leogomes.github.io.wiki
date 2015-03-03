## Misc
* http://stackoverflow.com/questions/6697709/are-java-directbytebuffer-wrappers-garbage-collected

***


[Useful tips from nmaurer](normanmaurer.me/presentations/2014-facebook-eng-netty)

## Configure high and low write watermarks
	Set sane WRITE_BUFFER_HIGH_WATER_MARK and WRITE_BUFFER_LOW_WATER_MARK
Server
```
ServerBootstrap bootstrap = new ServerBootstrap();
bootstrap.childOption(ChannelOption.WRITE_BUFFER_HIGH_WATER_MARK, 32 * 1024);
bootstrap.childOption(ChannelOption.WRITE_BUFFER_LOW_WATER_MARK, 8 * 1024);
```

Client
```
Bootstrap bootstrap = new Bootstrap();
bootstrap.option(ChannelOption.WRITE_BUFFER_HIGH_WATER_MARK, 32 * 1024);
bootstrap.option(ChannelOption.WRITE_BUFFER_LOW_WATER_MARK, 8 * 1024);
```
## Buffer type
```
Bootstrap bootstrap = new Bootstrap();
bootstrap.option(ChannelOption.ALLOCATOR, PooledByteBufAllocator.DEFAULT);
ServerBootstrap bootstrap = new ServerBootstrap();
bootstrap.childOption(ChannelOption.ALLOCATOR, PooledByteBufAllocator.DEFAULT);
```

## Remove blocking operations from EventLoop
c.f. adding to map / blocking queue


## Operations from inside ChannelHandler

```
public class YourHandler extends ChannelInboundHandlerAdapter {
  @Override
  public void channelActive(ChannelHandlerContext ctx) {
    // BAD (most of the times)
    ctx.channel().writeAndFlush(msg); 

    // GOOD
    ctx.writeAndFlush(msg); 
   }
}
```

Channel.* methods ⇒ the operation will start at the tail of the ChannelPipeline
ChannelHandlerContext.* methods => the operation will start from this `ChannelHandler to flow through the ChannelPipeline.
Use the shortest path as possible to get the maximal performance.

	
## To auto-read or not to auto-read

By default Netty will keep on reading data from the Channel once something is ready.
Need more fine grained control ?
```
channel.config().setAutoRead(false); 
channel.read(); 
channel.config().setAutoRead(true); 
```

Disable auto read == no more data will be read automatically of this Channel.
Tell the Channel to do one read operation once new data is ready
Enable again auto read == Netty will automatically read again
This can also be quite useful when writing proxy like applications!