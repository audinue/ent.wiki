### How To
Generating component set
```java
@ent.ComponentSet
interface Components {

    void Transform(
        float x, 
        float y, 
        float rotation, 
        @ent.Default("1")
        float scaleX,
        @ent.Default("1")
        float scaleY
    );
    
    void Image(String path);

    void AwtImage(
    	@ent.Internal
        String path, // cache key
        java.awt.Image image
    );
}
```
---
Creating an entity
```java
ent.Entity entity = world.createEntity();
```
---
Disposing an entity
```java
entity.dispose();
```
---
Creating a component
```java
Transform transform = entity.createComponent(Transform.TYPE);
```
---
Disposing a component
```java
transform.dispose();
```
---
Retrieving a component
```java
Transform transform = entity.get(Transform.TYPE);
```
---
Determining whether a component is available or not within an entity
```java
boolean hasTransform = entity.has(Transform.TYPE);
```
```java
private static final ComponentType imageAndImageRenderer 
	= Image.TYPE.and(ImageRenderer.TYPE);

boolean hasImageAndImageRenderer = entity.has(imageAndImageRenderer);
```
---
Creating a view
```java
private static final ent.View view = world.createView(Transform.TYPE);
```
---
Disposing all entities within a view
```java
view.disposeEntities();
```
---
Defining a system
```java
@ent.Input(Image.class)
@ent.Output(AwtImage.class)
public final class ImageToAwtImage extends ent.SystemA<Image> {

    private final ImageCache cache;

    public ImageToAwtImage(ent.World world, ImageCache cache) {
        super(world);
        this.cache = cache;
    }

    @Override
    public void update(Image a, Entity entity, long delta) {
        if (entity.has(AwtImage.TYPE)) {
            AwtImage awtImage = entity.get(AwtImage.TYPE);
            if (!awtImage.path.equals(a.path)) {
                awtImage.image = cache.get(a.path);
            }
        } else {
            AwtImage awtImage = entity.createComponent(AwtImage.TYPE);
            awtImage.path = a.path;
            awtImage.image = cache.get(a.path);
        }
    }
}

world.define(new ImageToAwtImage(world, imageCache));
```