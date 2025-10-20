# Introduction

The [SQuan.Helpers.SQLiteSpatial](https://www.nuget.org/packages/SQuan.Helpers.SQLiteSpatial) brings together [sqlite-net-pcl](https://www.nuget.org/packages/sqlite-net-pcl) with [NetTopologySuite](https://www.nuget.org/packages/NetTopologySuite) to enable spatial capabilities in SQLite for .NET applications. It uses WKT [Well-Known Text](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry) as the geometry format, allowing spatial data to be stored in text columns. Its spatial functions are loosely inspired by those in [PostGIS](https://postgis.net/docs/manual-1.5/ch08.html).

# Namespace

```c#
using SQuan.Helper.SQLiteSpatial;
```

# Example

## Starter Example

```c#
SQLiteSpatialConnection db = new(":memory:");
double area_50_units = db.ExecuteScalar<double>("SELECT ST_Area('POLYGON((10 10,20 10,20 20,10 10))')");
string? centroid_at_16_13 = db.ExecuteScalar<string>("SELECT ST_Centroid('POLYGON((10 10,20 10,20 20,10 10))')");
string? circle_buffer = db.ExecuteScalar<string>("SELECT ST_Buffer('POINT(10 10)', 5)");
```

## Basic spatial index example

```c#
public partial class UsaCities
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Color { get; set; } = "Black";
    public string Geometry { get; set; } = string.Empty;
}
```

```c#
// Create in-memory database. Create and populate UsaCities. Create and populate R*Tree spatial index.
SQLiteSpatialConnection db = new(":memory:");
string schema = """
CREATE TABLE UsaCities (Id INTEGER PRIMARY KEY, Name TEXT, Color TEXT, Geometry TEXT;
INSERT INTO UsaCities (Name, Color, Geometry) VALUES ('Los Angeles,CA', '#08102c', 'POINT(-118.2437 34.0522)');
INSERT INTO UsaCities (Name, Color, Geometry) VALUES ('New York,NY', '#65a1d3', 'POINT(-74.006 40.7128)');
CREATE VIRTUAL TABLE UsaCities_rtree USING rtree(Id, MinX, MaxX, MinY, MaxY);
INSERT INTO UsaCities_rtree SELECT Id, ST_MinX(geometry), ST_MaxX(geometry), ST_MinY(geometry), ST_MaxY(geometry) FROM UsaCities;
""";
foreach (var sql in schema.Split(';', StringSplitOptions.RemoveEmptyEntries)
{
    db.Execute(sql);
}
```

```c#
// Query the R*Tree spatial index.
var cities = db.Query<UsaCities>("""
SELECT *
FROM   UsaCities c,
       UsaCities_rtree r
WHERE  r.MinX <= -114.134458 AND r.MaxX >= -124.410607
AND    r.MinY <= 42.009659   AND r.MaxY >= 32.534231
AND    c.Id = r.Id
""");
foreach (var city in cities)
{
    // Do something with the matching city.
}
```

# C# Classes and Methods

## SQLiteSpatialConnection

Represents a specialized SQLiteConnection> that enables spatial capabilities for SQLite databases.
This class automatically enables spatial extensions upon initialization, allowing spatial queries and operations.

Constructor

 - SQLiteSpatialConnection SQLiteSpatialConnection(string databasePath, SQLiteOpenFlags openFlag)

### Constructor

Synopsis

```sql
SQLiteSpatialConnection SQLiteSpatialConnection(string databasePath, SQLiteOpenFlags openFlag)
```

Parameters

```c#
string databasePath
```

The file path to the SQLite database.

```c#
SQLiteOpenFlags openFlag
```

The flags controlling how the database is opened.
Defaults to `SQLiteOpenFlags.ReadWrite` | `SQLiteOpenFlags.Create` | `SQLiteOpenFlags.FullMutex`.

Description

Initializes a new instance of the SQLiteSpatialConnection class.
Enables spatial extensions for the underlying SQLite database connection.

## SQLiteSpatialExtensions

Extension methods for enabling and using spatial functions in SQLite connections.
Includes helpers for registering NetTopologySuite-based spatial functions and caching WKT geometries for performance.

Methods

 - NetTopologySuite.Geomerties.Geometry? ToGeometry(this string wkt)
 - void EnableSpatialExtensions(this SQLiteConnection db)

### ToGeometry

Synopsis

```c#
NetTopologySuite.Geomerties.Geometry? SQLiteSpatialExtensions.ToGeometry(this string wkt)
```

Parameters

`string wkt`

The WKT representation of the geometry.

Description

Obtains a Geometry object from its WKT representation, utilizing caching for performance.

### EnableSpatialExtensions

Synopsis

```c#
void SQLiteSpatialExtensions.EnableSpatialExtensions(this SQLiteConnection db)
```

Parameters

```c#
SQLiteConnection db
```

A SQLite connection.

Description

Applies spatial extensions to the given SQLite connection.

# SQL Functions

 - REAL [ST_Area](#st_area)(TEXT polygon_wkt) 
 - TEXT [ST_Boundary](#st_boundary)(TEXT wkt)
 - TEXT [ST_Buffer](#st_buffer)(TEXT wkt, REAL distance)
 - TEXT [ST_Centroid](#st_centroid)(TEXT wkt)
 - INTEGER [ST_Contains](#st_contains)(TEXT wkt, TEXT other_wkt)
 - TEXT [ST_ConvexHull](#st_convexhull)(TEXT wkt)
 - INTEGER [ST_CoveredBy](#st_coveredby)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_Covers](#st_covers)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_Crosses](#st_crosses)(TEXT wkt, TEXT other_wkt)
 - TEXT [ST_Difference](#st_difference)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_Disjoint](#st_disjoint)(TEXT wkt, other_wkt)
 - REAL [ST_Distance](#st_distance)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_Equals](#st_equals)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_EqualsExact](#st_equalsexact)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_EqualsNormalized](#st_equalsnormalized)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_EqualsTopologically](#st_equalstopologically)(TEXT wkt, TEXT other_wkt)
 - TEXT [ST_Envelope](#st_envelope)(TEXT wkt)
 - TEXT [ST_GeometryType](#st_geometrytype)(TEXT wkt)
 - REAL [ST_Height](#st_height)(TEXT wkt)
 - TEXT [ST_InteriorPoint](#st_interiorpoint)(wkt)
 - TEXT [ST_Intersection](#st_intersection)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_Intersects](#st_intersects)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_IsEmpty](#st_isempty)(TEXT wkt)
 - INTEGER [ST_IsGeometry](#st_isgeometry)(TEXT wkt)
 - INTEGER [ST_IsRectangle](#st_isrectangle)(TEXT wkt)
 - INTEGER [ST_IsSimple](#st_issimple)(TEXT wkt)
 - INTEGER [ST_IsValid](#st_isvalid)(TEXT wkt)
 - REAL [ST_Length](#st_length)(TEXT wkt)
 - REAL [ST_MaxX](#st_maxx)(TEXT wkt)
 - REAL [ST_MinX](#st_minx)(TEXT wkt)
 - REAL [ST_MaxY](#st_maxy)(TEXT wkt)
 - REAL [ST_MinY](#st_miny)(TEXT wkt)
 - TEXT [ST_Point](#st_point)(REAL x, REAL y)
 - TEXT [ST_Reverse](#st_reverse)(TEXT wkt)
 - TEXT [ST_SetSRID](#st_setsrid)(TEXT wkt, int srid)
 - INTEGER [ST_SRID](#st_srid)(TEXT wkt)
 - TEXT [ST_SymmetricDifference](#st_symmetricdifference)(TEXT wkt, TEXT other_wkt)
 - INTEGER [ST_Touches](#st_touches)(TEXT wkt, TEXT other_wkt)
 - TEXT [ST_Union](#st_union)(TEXT wkt, TEXT other_wkt)
 - REAL [ST_Width](#st_width)(TEXT wkt)
 - INTEGER [ST_Within](#st_within)(TEXT wkt, TEXT other_wkt)
 - REAL [ST_X](#st_x)(TEXT wkt)
 - REAL [ST_Y]($st_y)(wkt)

## ST_Area

Synopsis

```sql
REAL ST_Area(TEXT polygon_wkt)
```

Parameters

```sql
TEXT polygon_wkt
```

Well-Known Text (WKT) representation of a polygon geometry.
Format: "POLYGON ((x1 y1, x2 y2, ..., x1 y1))".
Coordinates define the outer ring and optionally inner rings (holes).

Description

Calculates the area of a polygon geometry provided in Well-Known Text (WKT) format. If the input is null or invalid, the method returns null. The area is computed assuming planar geometry and is expressed in the same units as the coordinate system of the input.

## ST_Boundary

Synopsis

```sql
TEXT ST_Boundary(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Computes the boundary of a geometry from its Well-Known Text (WKT) representation.
For a polygon, the boundary consists of its exterior and interior rings.
For a linestring, the boundary includes its endpoints.
Returns a WKT string representing the boundary geometry.

## ST_Buffer

Synopsis

```sql
TEXT ST_Buffer(TEXT wkt, REAL distance)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
REAL distance
```

The width of the buffer (may be positive, negative, or 0).

Description

Computes a buffer region around a geometry defined by its Well-Known Text (WKT) representation. The buffer is a polygon that encloses all points within the specified distance from the original geometry.

## ST_Centroid

Synopsis

```sql
TEXT ST_Centroid(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Calculates the geometric center (centroid) of a geometry provided in Well-Known Text (WKT) format. The centroid is the arithmetic mean position of all the points in the shape and may not necessarily lie within the geometry itself (e.g., for concave polygons).

## ST_Contains

Synopsis

```sql
INTEGER ST_Contains(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether one geometry contains another, based on their Well-Known Text (WKT) representations. The method returns 1 (true) if the first geometry completely contains the second, and 0 (false) otherwise.

## ST_ConvexHull

Synopsis

```sql
TEXT ST_ConvexHull(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Computes the convex hull of a geometry provided in Well-Known Text (WKT) format. The convex hull is the smallest convex polygon that fully encloses all points of the input geometry.

## ST_CoveredBy

Synopsis

```sql
INTEGER ST_CoveredBy(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether one geometry is spatially covered by another, based on their Well-Known Text (WKT) representations. A geometry is considered "covered by" another if every point of the first geometry lies within or on the boundary of the second geometry. The method returns 1 (true) if the first geometry is covered by the second, and 0 (false) otherwise.

## ST_Covers

Synopsis

```sql
INTEGER ST_Covers(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether one geometry spatially covers another, based on their Well-Known Text (WKT) representations. A geometry covers another if every point of the second geometry lies within or on the boundary of the first. The method returns 1 (true) if the first geometry covers the second, and 0 (false) otherwise.

## ST_Crosses

Synopsis

```sql
INTEGER ST_Crosses(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries cross each other, based on their Well-Known Text (WKT) representations. Two geometries cross if they share some but not all interior points, and the result of their intersection has a lower dimension than the maximum of the input geometries. The method returns 1 (true) if the first geometry crosses the second, and 0 (false) otherwise.

## ST_Difference

Synopsis

```sql
TEXT ST_Difference(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Computes the geometric difference between two geometries provided in Well-Known Text (WKT) format. The result is a new geometry representing the portion of the first geometry (wkt) that does not intersect with the second geometry (other_wkt).

## ST_Disjoint

Synopsis

```sql
INTEGER ST_Disjoint(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries are spatially disjoint, based on their Well-Known Text (WKT) representations. Two geometries are disjoint if they do not share any points - meaning their intersection is empty. The method returns 1 (true) if the two geometries are disjoint, and 0 (false) otherwise.

## ST_Distance

Synopsis

```sql
REAL ST_Distance(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Calculates the shortest distance between two geometries provided in Well-Known Text (WKT) format. The result is a non-negative value representing the minimum distance between any two points from the input geometries. If either input is null or invalid, the method returns null.

## ST_Equals

Synopsis

```sql
INTEGER ST_Equals(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries are topologically equal, based on their Well-Known Text (WKT) representations. Two geometries are considered topologically equal if they represent the same spatial structure, regardless of differences in coordinate order or representation. The method returns 1 (true) if the first geometry is topologically equal to the second, and 0 (false) otherwise.

## ST_EqualsExact

Synopsis

```sql
INTEGER ST_EqualsExact(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries are exactly equal in both shape and coordinate order, based on their Well-Known Text (WKT) representations. This method performs a strict comparison, requiring that both geometries have identical types, vertex sequences, and structure. The method returns 1 (true) if the first geometry is exactly equal to the second, and 0 (false) otherwise.

## ST_EqualsNormalized

Synopsis

```sql
INTEGER ST_EqualsNormalized(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries are equal after applying a normalization process, based on their Well-Known Text (WKT) representations. Normalized equality means the geometries are structurally and spatially identical after standardizing their internal representation (e.g., ordering of coordinates, ring orientation). The method returns 1 (true) if the first geometry is equal to the second, and 0 (false) otherwise.

## ST_EqualsTopologically

Synopsis

```sql
INTEGER ST_EqualsTopologically(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries are topologically equal, based on their Well-Known Text (WKT) representations. Two geometries are considered topologically equal if they represent the same spatial structure, regardless of differences in coordinate order or representation. The method returns 1 (true) if the first geometry is topologically equal to the second, and 0 (false) otherwise.

## ST_Envelope

Synopsis

```sql
TEXT ST_Envelope(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Computes the minimum bounding rectangle (MBR), also known as the envelope, of a geometry provided in Well-Known Text (WKT) format. The envelope is the smallest axis-aligned rectangle that fully contains the input geometry.

## ST_GeometryType

Synopsis

```sql
TEXT ST_GeometryType(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Returns the type of geometry represented by a Well-Known Text (WKT) string. This method identifies the geometry class and returns it as a string.

## ST_Height

Synopsis

```sql
ST_Height(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Calculates the height of the minimum bounding rectangle (MBR), also known as the envelope, for a given geometry in Well-Known Text (WKT) format. The height is the difference between the maximum and minimum Y-coordinates of the geometry's envelope.

## ST_InteriorPoint

Synopsis

```sql
TEXT ST_InteriorPoint(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Returns a point guaranteed to lie in the interior of a given geometry, based on its Well-Known Text (WKT) representation. This method is especially useful for labeling or anchoring geometries such as polygons or multipolygons.

## ST_Intersection

Synopsis

```sql
TEXT ST_Intersection(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Computes the geometric intersection of two geometries provided in Well-Known Text (WKT) format. The result is a new geometry representing the shared spatial area between the two inputs - where they overlap or touch.

## ST_Intersects

Synopsis

```sql
INTEGER ST_Intersects(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries intersect, based on their Well-Known Text (WKT) representations. Two geometries intersect if they share at least one point in space, including touching at boundaries or overlapping interiors. The method returns 1 (true) if the first geometry intersects the second, and 0 (false) otherwise.

## ST_IsEmpty

Synopsis

```sql
INTEGER ST_IsEmpty(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Tests whether the set of points covered in this Geometry is empty. Note this test is for topological emptiness, not structural emptiness. A collection containing only empty elements is reported as empty.  The method returns 1 (true) if the geometry is empty, and 0 (false) otherwise.

## ST_IsGeometry

Synopsis

```sql
INTEGER ST_IsGeometry(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Tests whether the text supplied is a valid Well-Known Text (WKT) representation of a geometry. The method returns 1 (true) if the text is a valid WKT representation of geometry, and 0 (false) otherwise.

## ST_IsRectangle

Synopsis

```sql
INTEGER ST_IsRectangle(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Determines whether a given geometry, provided in Well-Known Text (WKT) format, represents a valid axis-aligned rectangle. This method checks for rectangular shape, closed polygon structure, and right-angle alignment. The method returns 1 (true) if the geometry is a rectangle, and 0 (false) otherwise.

## ST_IsSimple

Synopsis

```sql
INTEGER ST_IsSimple(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Tests whether a given geometry, provided in Well-Known Text (WKT) format, is simple. Geometry is simple if it has no points of self-tangency, self-intersection, or other anomalous points. The method returns 1 (true) if the geometry is simple, and 0 (false) otherwise.

## ST_IsValid

Synopsis

```sql
INTEGER ST_IsValid(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Tests whether a given geometry, provided in Well-Known Text (WKT) format, is topologically valid according to the OGC SFS specification. The method returns 1 (true) if the geometry is valid, and 0 (false) otherwise.

## ST_Length

Synopsis

```sql
REAL ST_Length(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Calculates the total length of a geometry provided in Well-Known Text (WKT) format. This method is typically used for linear geometries such as LINESTRING or MULTILINESTRING, and returns the sum of all segment lengths. If the input is null or invalid, the method returns null.

## ST_MaxX

Synopsis

```sql
REAL ST_MaxX(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Returns the maximum X-coordinate of the envelope (Minimum Bounding Rectangle, or MBR) of a geometry provided in Well-Known Text (WKT) format. This value represents the rightmost horizontal extent of the geometry's bounding box. This method is especially useful for populating SQLite R*Tree indexes, which require bounding box coordinates (xmin, xmax, ymin, ymax) to efficiently index and search spatial data.

## ST_MinX

Synopsis

```sql
REAL ST_MinX(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Returns the minimum X-coordinate of the envelope (Minimum Bounding Rectangle, or MBR) of a geometry provided in Well-Known Text (WKT) format. This value represents the leftmost horizontal extent of the geometry's bounding box. This method is especially useful for populating SQLite R*Tree indexes, which require bounding box coordinates (xmin, xmax, ymin, ymax) to efficiently index and search spatial data.

## ST_MaxY

Synopsis

```sql
REAL ST_MaxY(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Returns the maximum Y-coordinate of the envelope (Minimum Bounding Rectangle, or MBR) of a geometry provided in Well-Known Text (WKT) format. This value represents the topmost vertical extent of the geometry's bounding box. This method is especially useful for populating SQLite R*Tree indexes, which require bounding box coordinates (xmin, xmax, ymin, ymax) to efficiently index and search spatial data.

## ST_MinY

Synopsis

```sql
REAL ST_MinY(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Returns the minimum Y-coordinate of the envelope (Minimum Bounding Rectangle, or MBR) of a geometry provided in Well-Known Text (WKT) format. This value represents the bottommost vertical extent of the geometry's bounding box. This method is especially useful for populating SQLite R*Tree indexes, which require bounding box coordinates (xmin, xmax, ymin, ymax) to efficiently index and search spatial data.

## ST_Point

Synopsis

```sql
TEXT ST_Point(REAL x, REAL y)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Constructs a POINT geometry in Well-Known Text (WKT) format using the provided x and y coordinates. This method is useful for generating spatial data from raw coordinate values.

## ST_Reverse

Synopsis

```sql
TEXT ST_Reverse(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Reverses the order of vertices in a linear geometry provided in Well-Known Text (WKT) format. This method is typically used with LINESTRING or MULTILINESTRING geometries to invert the direction of traversal.

## ST_SetSRID

Synopsis

```sql
TEXT ST_SetSRID(TEXT wkt, int srid)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
INTEGER srid
```
An integer representing the Spatial Reference System Identifier (e.g., 4326 for WGS 84, 3857 for Web Mercator).

Description

Assigns a Spatial Reference System Identifier (SRID) to a geometry represented in Well-Known Text (WKT) format. The SRID defines the coordinate system and projection used for interpreting the geometry's coordinates. This method does not alter the geometry itself, only its spatial reference metadata.

## ST_SRID

Synopsis

```sql
INTEGER ST_SRID(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Retrieves the Spatial Reference System Identifier (SRID) from a geometry represented in Well-Known Text (WKT) format. The SRID defines the coordinate system and projection used to interpret the geometry's coordinates.

## ST_SymmetricDifference

Synopsis

```sql
TEXT ST_SymmetricDifference(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Computes the symmetric difference between two geometries provided in Well-Known Text (WKT) format. The symmetric difference is the set of points that belong to either geometry but not to both — essentially the non-overlapping portions of the two inputs.

## ST_Touches

Synopsis

```sql
INTEGER ST_Touches(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether two geometries touch at their boundaries but do not overlap in their interiors, based on their Well-Known Text (WKT) representations. This method returns 1 (true) if the geometries share at least one boundary point and their interiors do not intersect, and 0 (false) otherwise.

## ST_Union

Synopsis

```sql
TEXT ST_Union(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Computes the spatial union of two geometries provided in Well-Known Text (WKT) format. The union operation returns a geometry that represents all points from both input geometries, merging overlapping areas and combining disjoint parts into a single result.

## ST_Width

Synopsis

```sql
ST_Width(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Calculates the width of the minimum bounding rectangle (MBR), also known as the envelope, for a given geometry in Well-Known Text (WKT) format. The width is the difference between the maximum and minimum X-coordinates of the geometry's envelope.

## ST_Within

Synopsis

```sql
INTEGER ST_Within(TEXT wkt, TEXT other_wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

```sql
TEXT other_wkt
```

Well-Known Text (WKT) representation of a secondary geometry.

Description

Determines whether the first geometry is completely contained within the second geometry, based on their Well-Known Text (WKT) representations. This method returns 1 (true) if every point of the first geometry lies inside the second geometry, including its boundary, and 0 (false) otherwise.

## ST_X

Synopsis

```sql
REAL ST_X(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Extracts the X-coordinate of the centroid (geometric center) of a geometry provided in Well-Known Text (WKT) format. The centroid represents the average position of all points in the geometry and is useful for labeling, spatial indexing, and geometric analysis.

## ST_Y

Synopsis

```sql
REAL ST_Y(TEXT wkt)
```

Parameters

```sql
TEXT wkt
```

Well-Known Text (WKT) representation of a geometry.

Description

Extracts the Y-coordinate of the centroid (geometric center) of a geometry provided in Well-Known Text (WKT) format. The centroid represents the average position of all points in the geometry and is useful for labeling, spatial indexing, and geometric analysis.
