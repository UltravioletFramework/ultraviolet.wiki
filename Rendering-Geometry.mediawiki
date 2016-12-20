== Downloads ==
{{Downloads}}

== Navigation ==

* [[Sample Projects]]
** Previous: [[Sample 2 - Handling Input]]
** Next: [[Sample 4 - Content Management]]

== Overview ==

Having established the basic framework of our application, we can now begin to render content to the application window. This sample will provide an overview of Ultraviolet's low-level polygon rendering functionality. Higher-level abstractions such as sprites and text will be covered in subsequent samples.

== Getting Started ==

[[Sample 1 - Creating an Ultraviolet Application|The first sample project]] demonstrated how to create a screen on which to render, and now we're going to take that base and actually do some rendering. To begin, we need to implement the {{Code|OnDrawing()}} method provided by {{Code|UltravioletApplication}}, which has the following signature:

<source lang="csharp">
protected override void OnDrawing(UltravioletTime time)
{
    base.OnDrawing(time);
}
</source>

The {{Code|OnDrawing()}} method is called every time Ultraviolet wants to render the application's primary window. The {{Code|time}} parameter tells us how much time has passed since the screen was last drawn.

We'll get started by implementing the graphics programming equivalent of "Hello World": a spinning triangle. But before we do this, we'll need to add a few new resources to our {{Code|OnLoadingContent()}} method.

<source lang="csharp">
protected override void OnLoadingContent()
{
    LoadInputBindings();

    this.effect = BasicEffect.Create();
            
    this.vbuffer = VertexBuffer.Create<VertexPositionColor>(3);
    this.vbuffer.SetData<VertexPositionColor>(new []
    {
        new VertexPositionColor(new Vector3(0, 1, 0), Color.Red),
        new VertexPositionColor(new Vector3(1, -1, 0), Color.Lime),
        new VertexPositionColor(new Vector3(-1, -1, 0), Color.Blue),
    });

    this.geometryStream = GeometryStream.Create();
    this.geometryStream.Attach(this.vbuffer);

    base.OnLoadingContent();
}

// ...

private BasicEffect basicEffect;
private VertexBuffer vertexBuffer;
private GeometryStream geometryStream;
</source>

Note that these resources are all defined in the {{Code|TwistedLogik.Ultraviolet.Graphics}} namespace; be sure to add the appropriate {{Code|using}} statement.

Let's go through each of these new resources one by one.

The {{Code|BasicEffect}} class is derived from the {{Code|Effect}} class. An {{Code|Effect}} is basically a package of related shader programs; the {{Code|BasicEffect}} class is a special, built-in effect intended for debug rendering. It contains the most basic functionality necessary to render a polygon to the screen.

The {{Code|VertexBuffer}} class is used to store vertex data. In this sample, we specify that the buffer contains one of Ultraviolet's built-in vertex types, {{Code|VertexPositionColor}}, which contains a 3D position value and a vertex color value. We then use the {{Code|SetData()}} method to fill the buffer with actual vertex data, which represents the triangle that we want to draw.

Finally, the {{Code|GeometryStream}} class encapsulates all of the information needed to draw a particular piece of geometry. We attach our vertex buffer to our geometry stream to indicate that the buffer is the stream's source of vertex data. In more advanced scenarios, we could attach multiple vertex buffers if we wished to draw different pieces of vertex data from different sources. We could also attach an index buffer to improve the efficiency of our rendering; however, that won't be necessary for this sample.

== Drawing to the Screen ==

Now that we have all of the necessary resources in place, we can begin adding code to {{Code|OnDrawing()}}.

The first thing we need to do is tell our {{Code|BasicEffect}} instance how we want it to transform our vertex data. We do this by specifying a world, view, and projection matrix. We'll also enable vertex colors to make things a bit more visually interesting.

<source lang="csharp">
var gfx         = Ultraviolet.GetGraphics();
var window      = Ultraviolet.GetPlatform().Windows.GetPrimary();
var aspectRatio = window.ClientSize.Width / (float)window.ClientSize.Height;

effect.World              = Matrix.CreateRotationY((float)(2.0 * Math.PI * time.TotalTime.TotalSeconds));
effect.View               = Matrix.CreateLookAt(new Vector3(0, 0, 5), Vector3.Zero, Vector3.Up);
effect.Projection         = Matrix.CreatePerspectiveFieldOfView((float)Math.PI / 4f, aspectRatio, 1f, 1000f);
effect.VertexColorEnabled = true;
</source>

The ''world'' matrix, which represents the rendered object's position, is created using the {{Code|CreateRotationY()}} method on {{Code|Matrix}}. This method takes as its parameter the amount that the object should be rotated, in radians, around its y-axis. Here, we use the {{Code|time}} parameter of the {{Code|OnDrawing()}} method to make the triangle rotate once (i.e., 2&pi; radians) every second.

The ''view'' matrix, which represents the camera, is created using the {{Code|CreateLookAt()}} method on {{Code|Matrix}}. This method can be thought of as creating a camera at a specified position in the world which is looking at a second position. We place our camera at <math>(0, 0, 5)</math> and point it at the origin at <math>(0, 0, 0)</math>.

The ''projection'' matrix, which tells the graphics device how to project the 3D scene onto the 2D backbuffer, it created using the {{Code|CreatePerspectiveFieldOfView()}} method on {{Code|Matrix}}. This projection gives us perspective&mdash;in other words, things get smaller the farther away they are&mdash;and creates a view frustum with the specified field of view and aspect ratio.

With our effect configured, we can now use it to draw our geometry. For now, we'll stick to its default technique. Since we haven't changed it ourselves, that's the one currently exposed via the {{Code|CurrentTechnique}} property on {{Code|Effect}}.

<source lang="csharp">
foreach (var pass in this.effect.CurrentTechnique.Passes)
{
    pass.Apply();

    gfx.SetRasterizerState(RasterizerState.CullNone);
    gfx.SetGeometryStream(geometryStream);
    gfx.DrawPrimitives(PrimitiveType.TriangleList, 0, 1);
}
</source>

An effect technique can have multiple passes, each of which requires the geometry to be redrawn. {{Code|BasicEffect}} only has one, but the code above has been written such that it will work with any kind of {{Code|Effect}}.

Once the effect pass has been applied to the graphics device, we have to do three things to render our geometry. 

First, we set the rasterizer state to {{Code|CullNone}}. By default, Ultraviolet uses counter-clockwise backface culling, which would cause our triangle to disappear when it faced away from the camera. The {{Code|CullNone}} setting disables this behavior.

Once our device state is properly set, we need to tell Ultraviolet which geometry stream to render from, which we do using the {{Code|SetGeometryStream()}} method.

Finally, we call the {{Code|DrawPrimitives()}} method. This instructs the graphics device to read geometry data from the current geometry stream and render it to the screen. We specify that the geometry stream contains a triangle list with a single triangle in it.

== Result ==

With our rendering code in place, our application now produces the expected result: a spinning, colored triangle.

[[File:Sample3_Figure1.jpg|Figure 1]]
