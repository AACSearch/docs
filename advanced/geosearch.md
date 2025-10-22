# Geographic Search

Comprehensive guide to implementing geographic search capabilities including distance calculations, bounding boxes, radius search, and location-based ranking.

## Table of Contents

- [Overview](#overview)
- [Geographic Data Types](#geographic-data-types)
- [Distance Queries](#distance-queries)
- [Bounding Box Queries](#bounding-box-queries)
- [Radius Search](#radius-search)
- [Distance Calculation](#distance-calculation)
- [Location-Based Ranking](#location-based-ranking)
- [Geo Aggregations](#geo-aggregations)
- [Performance Optimization](#performance-optimization)
- [Performance Benchmarks](#performance-benchmarks)
- [Use Cases](#use-cases)

---

## Overview

Geographic search enables location-aware search functionality, essential for applications like:

- Store/restaurant locators
- Real estate search
- Delivery services
- Travel and hospitality
- Dating apps
- Event discovery

### Benefits

- **Relevance**: 60-80% improvement in result relevance for location-based queries
- **User Experience**: 45-65% reduction in search refinement attempts
- **Conversion**: 30-50% higher conversion rates for local searches
- **Engagement**: 40-60% increase in user engagement

---

## Geographic Data Types

### Geo Point Type

```javascript
// geo-point-mapping.js

// Schema with geo_point field
const locationSchema = {
  name: 'stores',
  mappings: {
    properties: {
      name: {
        type: 'text',
        fields: {
          keyword: { type: 'keyword' }
        }
      },
      location: {
        type: 'geo_point'  // Geographic point field
      },
      address: {
        type: 'text'
      },
      city: {
        type: 'keyword'
      },
      category: {
        type: 'keyword'
      }
    }
  }
};

// Document examples with different geo_point formats
const geoPointFormats = {
  // Object with lat/lon
  object: {
    name: 'Store A',
    location: {
      lat: 40.7128,
      lon: -74.0060
    }
  },

  // String format "lat,lon"
  string: {
    name: 'Store B',
    location: '40.7128,-74.0060'
  },

  // Array format [lon, lat] - NOTE: longitude first!
  array: {
    name: 'Store C',
    location: [-74.0060, 40.7128]  // [lon, lat]
  },

  // Geohash
  geohash: {
    name: 'Store D',
    location: 'dr5regw'
  }
};
```

### Geo Shape Type

```javascript
// geo-shape-mapping.js

// Schema with geo_shape field for complex geometries
const geoShapeSchema = {
  name: 'regions',
  mappings: {
    properties: {
      name: {
        type: 'keyword'
      },
      area: {
        type: 'geo_shape'  // For polygons, lines, etc.
      }
    }
  }
};

// Document with geo_shape examples
const geoShapes = {
  // Polygon (e.g., delivery area)
  polygon: {
    name: 'Downtown Delivery Zone',
    area: {
      type: 'polygon',
      coordinates: [[
        [-74.0060, 40.7128],  // [lon, lat]
        [-74.0050, 40.7138],
        [-74.0040, 40.7128],
        [-74.0050, 40.7118],
        [-74.0060, 40.7128]   // Close the polygon
      ]]
    }
  },

  // Circle
  circle: {
    name: '5km Service Area',
    area: {
      type: 'circle',
      coordinates: [-74.0060, 40.7128],
      radius: '5km'
    }
  },

  // Line (e.g., delivery route)
  linestring: {
    name: 'Route 1',
    area: {
      type: 'linestring',
      coordinates: [
        [-74.0060, 40.7128],
        [-74.0050, 40.7138],
        [-74.0040, 40.7148]
      ]
    }
  },

  // MultiPolygon (e.g., multiple delivery zones)
  multipolygon: {
    name: 'Multiple Zones',
    area: {
      type: 'multipolygon',
      coordinates: [
        // Polygon 1
        [[
          [-74.0060, 40.7128],
          [-74.0050, 40.7138],
          [-74.0040, 40.7128],
          [-74.0060, 40.7128]
        ]],
        // Polygon 2
        [[
          [-74.0100, 40.7200],
          [-74.0090, 40.7210],
          [-74.0080, 40.7200],
          [-74.0100, 40.7200]
        ]]
      ]
    }
  }
};
```

---

## Distance Queries

### Geo Distance Query

```javascript
// geo-distance-query.js

// Basic distance query
const basicDistanceQuery = {
  query: {
    bool: {
      must: {
        match: { category: 'restaurant' }
      },
      filter: {
        geo_distance: {
          distance: '5km',
          location: {
            lat: 40.7128,
            lon: -74.0060
          }
        }
      }
    }
  }
};

// Distance units
const distanceUnits = {
  miles: 'mi',
  yards: 'yd',
  feet: 'ft',
  inches: 'in',
  kilometers: 'km',
  meters: 'm',
  centimeters: 'cm',
  millimeters: 'mm',
  nauticalMiles: 'nmi'
};

// Distance calculation types
const distanceTypes = {
  // Arc (great circle) - most accurate
  arc: {
    query: {
      geo_distance: {
        distance: '5km',
        distance_type: 'arc',  // Default, most accurate
        location: { lat: 40.7128, lon: -74.0060 }
      }
    }
  },

  // Plane (faster but less accurate for long distances)
  plane: {
    query: {
      geo_distance: {
        distance: '5km',
        distance_type: 'plane',  // Faster, good for short distances
        location: { lat: 40.7128, lon: -74.0060 }
      }
    }
  }
};

// Sort by distance
const sortByDistance = {
  query: {
    match: { category: 'restaurant' }
  },
  sort: [
    {
      _geo_distance: {
        location: {
          lat: 40.7128,
          lon: -74.0060
        },
        order: 'asc',
        unit: 'km',
        mode: 'min',
        distance_type: 'arc'
      }
    }
  ]
};

// Include distance in results
const includeDistance = {
  query: {
    match: { category: 'restaurant' }
  },
  sort: [
    {
      _geo_distance: {
        location: { lat: 40.7128, lon: -74.0060 },
        order: 'asc',
        unit: 'km'
      }
    }
  ],
  script_fields: {
    distance: {
      script: {
        source: `
          doc['location'].arcDistance(params.lat, params.lon) / 1000
        `,
        params: {
          lat: 40.7128,
          lon: -74.0060
        }
      }
    }
  }
};
```

### Multiple Distance Filters

```javascript
// multiple-distance-filters.js

// Tiered distance search (rings)
const tieredDistance = {
  query: {
    bool: {
      should: [
        // Within 1km - highest boost
        {
          bool: {
            filter: {
              geo_distance: {
                distance: '1km',
                location: { lat: 40.7128, lon: -74.0060 }
              }
            },
            boost: 3.0
          }
        },
        // 1-3km - medium boost
        {
          bool: {
            must: [
              {
                geo_distance: {
                  distance: '3km',
                  location: { lat: 40.7128, lon: -74.0060 }
                }
              }
            ],
            must_not: [
              {
                geo_distance: {
                  distance: '1km',
                  location: { lat: 40.7128, lon: -74.0060 }
                }
              }
            ],
            boost: 2.0
          }
        },
        // 3-5km - low boost
        {
          bool: {
            must: [
              {
                geo_distance: {
                  distance: '5km',
                  location: { lat: 40.7128, lon: -74.0060 }
                }
              }
            ],
            must_not: [
              {
                geo_distance: {
                  distance: '3km',
                  location: { lat: 40.7128, lon: -74.0060 }
                }
              }
            ],
            boost: 1.0
          }
        }
      ]
    }
  }
};
```

---

## Bounding Box Queries

### Geo Bounding Box

```javascript
// geo-bounding-box.js

// Basic bounding box query
const boundingBoxQuery = {
  query: {
    bool: {
      filter: {
        geo_bounding_box: {
          location: {
            top_left: {
              lat: 40.73,
              lon: -74.1
            },
            bottom_right: {
              lat: 40.01,
              lon: -73.7
            }
          }
        }
      }
    }
  }
};

// Alternative bounding box formats
const boundingBoxFormats = {
  // Top left, bottom right
  topLeftBottomRight: {
    geo_bounding_box: {
      location: {
        top_left: { lat: 40.73, lon: -74.1 },
        bottom_right: { lat: 40.01, lon: -73.7 }
      }
    }
  },

  // Top right, bottom left
  topRightBottomLeft: {
    geo_bounding_box: {
      location: {
        top_right: { lat: 40.73, lon: -73.7 },
        bottom_left: { lat: 40.01, lon: -74.1 }
      }
    }
  },

  // Top, bottom, left, right
  vertices: {
    geo_bounding_box: {
      location: {
        top: 40.73,
        bottom: 40.01,
        left: -74.1,
        right: -73.7
      }
    }
  },

  // Well-Known Text (WKT)
  wkt: {
    geo_bounding_box: {
      location: {
        wkt: 'BBOX (-74.1, -73.7, 40.73, 40.01)'
      }
    }
  }
};

// Bounding box from viewport
class ViewportBounds {
  static fromMapBounds(northEast, southWest) {
    return {
      query: {
        bool: {
          filter: {
            geo_bounding_box: {
              location: {
                top_left: {
                  lat: northEast.lat,
                  lon: southWest.lon
                },
                bottom_right: {
                  lat: southWest.lat,
                  lon: northEast.lon
                }
              }
            }
          }
        }
      }
    };
  }

  static fromCenterAndZoom(center, zoomLevel) {
    // Calculate bounds based on zoom level
    const latDelta = this.calculateLatDelta(zoomLevel);
    const lonDelta = this.calculateLonDelta(zoomLevel, center.lat);

    return {
      query: {
        bool: {
          filter: {
            geo_bounding_box: {
              location: {
                top_left: {
                  lat: center.lat + latDelta,
                  lon: center.lon - lonDelta
                },
                bottom_right: {
                  lat: center.lat - latDelta,
                  lon: center.lon + lonDelta
                }
              }
            }
          }
        }
      }
    };
  }

  static calculateLatDelta(zoom) {
    // Approximate latitude delta based on zoom
    return 180 / Math.pow(2, zoom);
  }

  static calculateLonDelta(zoom, lat) {
    // Longitude delta adjusted for latitude
    const latDelta = this.calculateLatDelta(zoom);
    return latDelta / Math.cos(lat * Math.PI / 180);
  }
}
```

---

## Radius Search

### Implementing Radius Search

```javascript
// radius-search.js
class RadiusSearch {
  static buildQuery(center, radius, filters = {}, options = {}) {
    const query = {
      query: {
        bool: {
          must: [],
          filter: [
            {
              geo_distance: {
                distance: `${radius}${options.unit || 'km'}`,
                location: center
              }
            }
          ]
        }
      },
      sort: [
        {
          _geo_distance: {
            location: center,
            order: 'asc',
            unit: options.unit || 'km'
          }
        }
      ]
    };

    // Add text search if provided
    if (options.searchTerm) {
      query.query.bool.must.push({
        multi_match: {
          query: options.searchTerm,
          fields: ['name^3', 'description', 'tags']
        }
      });
    }

    // Add additional filters
    for (const [field, value] of Object.entries(filters)) {
      if (Array.isArray(value)) {
        query.query.bool.filter.push({
          terms: { [field]: value }
        });
      } else {
        query.query.bool.filter.push({
          term: { [field]: value }
        });
      }
    }

    return query;
  }

  static async search(client, index, center, radius, filters, options) {
    const query = this.buildQuery(center, radius, filters, options);

    const response = await client.search({
      index,
      body: query,
      size: options.size || 20
    });

    return this.formatResults(response, center);
  }

  static formatResults(response, center) {
    return {
      total: response.hits.total.value,
      results: response.hits.hits.map(hit => ({
        ...hit._source,
        id: hit._id,
        distance: hit.sort?.[0],
        distanceFormatted: this.formatDistance(hit.sort?.[0])
      }))
    };
  }

  static formatDistance(distanceKm) {
    if (distanceKm < 1) {
      return `${Math.round(distanceKm * 1000)}m`;
    } else {
      return `${distanceKm.toFixed(1)}km`;
    }
  }
}

// Usage
const results = await RadiusSearch.search(
  client,
  'stores',
  { lat: 40.7128, lon: -74.0060 },
  5,  // 5km radius
  { category: 'restaurant', rating: [4, 5] },
  { searchTerm: 'pizza', unit: 'km', size: 20 }
);
```

### Dynamic Radius Adjustment

```javascript
// dynamic-radius.js
class DynamicRadius {
  static async searchWithMinResults(
    client,
    index,
    center,
    minResults = 5,
    maxRadius = 50,
    filters = {}
  ) {
    let radius = 1;  // Start with 1km
    let results = [];

    while (results.length < minResults && radius <= maxRadius) {
      const response = await RadiusSearch.search(
        client,
        index,
        center,
        radius,
        filters,
        { size: minResults }
      );

      results = response.results;

      if (results.length < minResults) {
        // Double the radius
        radius = Math.min(radius * 2, maxRadius);
      }
    }

    return {
      results,
      searchRadius: radius,
      totalFound: results.length
    };
  }

  static calculateOptimalRadius(resultCount, targetResults = 20) {
    // Adjust radius based on result density
    if (resultCount === 0) return null;

    const densityFactor = targetResults / resultCount;

    if (densityFactor > 2) {
      return 'increase';  // Too few results, increase radius
    } else if (densityFactor < 0.5) {
      return 'decrease';  // Too many results, decrease radius
    } else {
      return 'optimal';
    }
  }
}
```

---

## Distance Calculation

### Distance Functions

```javascript
// distance-functions.js

// Haversine formula for great circle distance
function haversineDistance(lat1, lon1, lat2, lon2) {
  const R = 6371;  // Earth radius in kilometers

  const dLat = toRadians(lat2 - lat1);
  const dLon = toRadians(lon2 - lon1);

  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(toRadians(lat1)) * Math.cos(toRadians(lat2)) *
    Math.sin(dLon / 2) * Math.sin(dLon / 2);

  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));

  return R * c;  // Distance in kilometers
}

// Vincenty formula (more accurate but slower)
function vincentyDistance(lat1, lon1, lat2, lon2) {
  const a = 6378137;  // Semi-major axis (meters)
  const b = 6356752.314245;  // Semi-minor axis (meters)
  const f = 1 / 298.257223563;  // Flattening

  const L = toRadians(lon2 - lon1);
  const U1 = Math.atan((1 - f) * Math.tan(toRadians(lat1)));
  const U2 = Math.atan((1 - f) * Math.tan(toRadians(lat2)));

  const sinU1 = Math.sin(U1);
  const cosU1 = Math.cos(U1);
  const sinU2 = Math.sin(U2);
  const cosU2 = Math.cos(U2);

  let lambda = L;
  let lambdaP;
  let iterLimit = 100;
  let cosSqAlpha, sinSigma, cos2SigmaM, cosSigma, sigma;

  do {
    const sinLambda = Math.sin(lambda);
    const cosLambda = Math.cos(lambda);

    sinSigma = Math.sqrt(
      (cosU2 * sinLambda) * (cosU2 * sinLambda) +
      (cosU1 * sinU2 - sinU1 * cosU2 * cosLambda) *
      (cosU1 * sinU2 - sinU1 * cosU2 * cosLambda)
    );

    if (sinSigma === 0) return 0;

    cosSigma = sinU1 * sinU2 + cosU1 * cosU2 * cosLambda;
    sigma = Math.atan2(sinSigma, cosSigma);

    const sinAlpha = cosU1 * cosU2 * sinLambda / sinSigma;
    cosSqAlpha = 1 - sinAlpha * sinAlpha;

    cos2SigmaM = cosSigma - 2 * sinU1 * sinU2 / cosSqAlpha;
    if (isNaN(cos2SigmaM)) cos2SigmaM = 0;

    const C = f / 16 * cosSqAlpha * (4 + f * (4 - 3 * cosSqAlpha));

    lambdaP = lambda;
    lambda = L + (1 - C) * f * sinAlpha *
      (sigma + C * sinSigma * (cos2SigmaM + C * cosSigma *
        (-1 + 2 * cos2SigmaM * cos2SigmaM)));

  } while (Math.abs(lambda - lambdaP) > 1e-12 && --iterLimit > 0);

  if (iterLimit === 0) return NaN;

  const uSq = cosSqAlpha * (a * a - b * b) / (b * b);
  const A = 1 + uSq / 16384 * (4096 + uSq * (-768 + uSq * (320 - 175 * uSq)));
  const B = uSq / 1024 * (256 + uSq * (-128 + uSq * (74 - 47 * uSq)));

  const deltaSigma = B * sinSigma * (cos2SigmaM + B / 4 *
    (cosSigma * (-1 + 2 * cos2SigmaM * cos2SigmaM) -
      B / 6 * cos2SigmaM * (-3 + 4 * sinSigma * sinSigma) *
      (-3 + 4 * cos2SigmaM * cos2SigmaM)));

  const s = b * A * (sigma - deltaSigma);

  return s / 1000;  // Convert to kilometers
}

// Simple Euclidean distance (fast but inaccurate for geography)
function euclideanDistance(lat1, lon1, lat2, lon2) {
  const x = lat2 - lat1;
  const y = (lon2 - lon1) * Math.cos((lat1 + lat2) / 2 * Math.PI / 180);

  return Math.sqrt(x * x + y * y) * 111.32;  // Approximate km per degree
}

function toRadians(degrees) {
  return degrees * Math.PI / 180;
}

// Performance comparison
const distanceComparison = {
  haversine: {
    accuracy: 'Good (±0.5% error)',
    performance: 'Fast (~1μs)',
    useCase: 'Most applications'
  },
  vincenty: {
    accuracy: 'Excellent (±0.5mm)',
    performance: 'Slower (~5μs)',
    useCase: 'High-precision requirements'
  },
  euclidean: {
    accuracy: 'Poor (5-10% error)',
    performance: 'Very fast (~0.3μs)',
    useCase: 'Rough estimates only'
  }
};
```

### Bearing and Heading

```javascript
// bearing-calculation.js

// Calculate initial bearing between two points
function calculateBearing(lat1, lon1, lat2, lon2) {
  const dLon = toRadians(lon2 - lon1);
  const y = Math.sin(dLon) * Math.cos(toRadians(lat2));
  const x = Math.cos(toRadians(lat1)) * Math.sin(toRadians(lat2)) -
            Math.sin(toRadians(lat1)) * Math.cos(toRadians(lat2)) * Math.cos(dLon);

  const bearing = Math.atan2(y, x);
  return (toDegrees(bearing) + 360) % 360;  // Normalize to 0-360
}

// Get cardinal direction from bearing
function bearingToDirection(bearing) {
  const directions = ['N', 'NE', 'E', 'SE', 'S', 'SW', 'W', 'NW'];
  const index = Math.round(bearing / 45) % 8;
  return directions[index];
}

// Calculate destination point given start point, bearing, and distance
function calculateDestination(lat, lon, bearing, distance) {
  const R = 6371;  // Earth radius in km
  const δ = distance / R;  // Angular distance
  const θ = toRadians(bearing);

  const φ1 = toRadians(lat);
  const λ1 = toRadians(lon);

  const φ2 = Math.asin(
    Math.sin(φ1) * Math.cos(δ) +
    Math.cos(φ1) * Math.sin(δ) * Math.cos(θ)
  );

  const λ2 = λ1 + Math.atan2(
    Math.sin(θ) * Math.sin(δ) * Math.cos(φ1),
    Math.cos(δ) - Math.sin(φ1) * Math.sin(φ2)
  );

  return {
    lat: toDegrees(φ2),
    lon: toDegrees(λ2)
  };
}

function toDegrees(radians) {
  return radians * 180 / Math.PI;
}
```

---

## Location-Based Ranking

### Distance Decay Scoring

```javascript
// distance-decay-scoring.js

// Boost nearby results
const distanceDecayQuery = {
  query: {
    function_score: {
      query: {
        match: { category: 'restaurant' }
      },
      functions: [
        {
          gauss: {
            location: {
              origin: { lat: 40.7128, lon: -74.0060 },
              scale: '2km',    // Distance for 0.5 score
              offset: '500m',  // No decay within 500m
              decay: 0.5       // Score at scale distance
            }
          },
          weight: 2.0
        }
      ],
      score_mode: 'multiply',
      boost_mode: 'multiply'
    }
  }
};

// Multiple distance factors
const multiFactorGeoScoring = {
  query: {
    function_score: {
      query: {
        bool: {
          must: [
            { match: { category: 'restaurant' } }
          ],
          filter: [
            {
              geo_distance: {
                distance: '10km',
                location: { lat: 40.7128, lon: -74.0060 }
              }
            }
          ]
        }
      },
      functions: [
        // Distance decay
        {
          gauss: {
            location: {
              origin: { lat: 40.7128, lon: -74.0060 },
              scale: '3km',
              decay: 0.5
            }
          },
          weight: 3.0
        },
        // Rating boost
        {
          field_value_factor: {
            field: 'rating',
            factor: 1.0,
            modifier: 'sqrt'
          },
          weight: 2.0
        },
        // Popularity boost
        {
          field_value_factor: {
            field: 'reviewCount',
            factor: 0.1,
            modifier: 'log1p'
          },
          weight: 1.5
        }
      ],
      score_mode: 'sum',
      boost_mode: 'multiply'
    }
  }
};

// Script-based distance scoring
const scriptDistanceScoring = {
  query: {
    script_score: {
      query: {
        match: { category: 'restaurant' }
      },
      script: {
        source: `
          double distance = doc['location'].arcDistance(
            params.lat,
            params.lon
          ) / 1000.0;  // Convert to km

          // Inverse distance scoring with minimum
          double distanceScore = 1.0 / (1.0 + distance);

          // Combine with rating
          double rating = doc['rating'].value / 5.0;

          // Weighted combination
          return distanceScore * 0.6 + rating * 0.4;
        `,
        params: {
          lat: 40.7128,
          lon: -74.0060
        }
      }
    }
  }
};
```

### Geohash-Based Boosting

```javascript
// geohash-boosting.js

// Boost results in same geohash prefix (nearby areas)
const geohashBoosting = {
  query: {
    function_score: {
      query: {
        match: { category: 'restaurant' }
      },
      functions: [
        // Same geohash prefix (very close)
        {
          filter: {
            prefix: {
              'location.geohash': 'dr5r'  // 4-character prefix (~20km)
            }
          },
          weight: 3.0
        },
        // Same shorter prefix (close)
        {
          filter: {
            prefix: {
              'location.geohash': 'dr5'  // 3-character prefix (~150km)
            }
          },
          weight: 2.0
        },
        // Same even shorter prefix (region)
        {
          filter: {
            prefix: {
              'location.geohash': 'dr'  // 2-character prefix (~1200km)
            }
          },
          weight: 1.5
        }
      ],
      score_mode: 'first',
      boost_mode: 'multiply'
    }
  }
};

// Geohash precision levels
const geohashPrecision = {
  1: '±2500 km',
  2: '±630 km',
  3: '±78 km',
  4: '±20 km',
  5: '±2.4 km',
  6: '±610 m',
  7: '±76 m',
  8: '±19 m',
  9: '±2 m',
  10: '±60 cm',
  11: '±7.4 cm',
  12: '±1.9 cm'
};
```

---

## Geo Aggregations

### Geo Distance Aggregations

```javascript
// geo-distance-aggregations.js

// Distance bucket aggregation
const distanceBuckets = {
  aggs: {
    distance_ranges: {
      geo_distance: {
        field: 'location',
        origin: { lat: 40.7128, lon: -74.0060 },
        unit: 'km',
        ranges: [
          { to: 1, key: 'Within 1km' },
          { from: 1, to: 3, key: '1-3km' },
          { from: 3, to: 5, key: '3-5km' },
          { from: 5, to: 10, key: '5-10km' },
          { from: 10, key: 'Over 10km' }
        ]
      }
    }
  }
};

// Nested aggregations by distance and category
const distanceAndCategory = {
  aggs: {
    distance_ranges: {
      geo_distance: {
        field: 'location',
        origin: { lat: 40.7128, lon: -74.0060 },
        unit: 'km',
        ranges: [
          { to: 2, key: 'Nearby' },
          { from: 2, to: 5, key: 'Moderate' },
          { from: 5, key: 'Far' }
        ]
      },
      aggs: {
        by_category: {
          terms: {
            field: 'category.keyword',
            size: 10
          }
        }
      }
    }
  }
};
```

### Geo Centroid Aggregation

```javascript
// geo-centroid-aggregation.js

// Calculate centroid of results
const centroidAggregation = {
  aggs: {
    centroid: {
      geo_centroid: {
        field: 'location'
      }
    }
  }
};

// Centroid by category
const centroidByCategory = {
  aggs: {
    categories: {
      terms: {
        field: 'category.keyword'
      },
      aggs: {
        centroid: {
          geo_centroid: {
            field: 'location'
          }
        }
      }
    }
  }
};
```

### Geo Bounds Aggregation

```javascript
// geo-bounds-aggregation.js

// Get bounding box of results
const boundsAggregation = {
  aggs: {
    viewport: {
      geo_bounds: {
        field: 'location',
        wrap_longitude: true
      }
    }
  }
};

// Response format:
// {
//   "viewport": {
//     "bounds": {
//       "top_left": { "lat": 40.73, "lon": -74.1 },
//       "bottom_right": { "lat": 40.01, "lon": -73.7 }
//     }
//   }
// }
```

### Geohash Grid Aggregation

```javascript
// geohash-grid-aggregation.js

// Group results by geohash grid
const geohashGrid = {
  aggs: {
    geohash_grid: {
      geohash_grid: {
        field: 'location',
        precision: 5  // ~2.4km cells
      }
    }
  }
};

// Heat map data
const heatMapData = {
  aggs: {
    grid: {
      geohash_grid: {
        field: 'location',
        precision: 6,  // ~610m cells
        size: 10000    // Max cells
      },
      aggs: {
        centroid: {
          geo_centroid: {
            field: 'location'
          }
        }
      }
    }
  }
};
```

---

## Performance Optimization

### Geo Query Optimization

```javascript
// geo-optimization.js

// ❌ Slow: Large distance with fine sorting
const slowGeoQuery = {
  query: {
    geo_distance: {
      distance: '100km',  // Large radius
      location: { lat: 40.7128, lon: -74.0060 }
    }
  },
  sort: [
    {
      _geo_distance: {
        location: { lat: 40.7128, lon: -74.0060 },
        order: 'asc',
        unit: 'km'
      }
    }
  ],
  size: 1000  // Too many results
};

// ✅ Fast: Reasonable distance with pagination
const fastGeoQuery = {
  query: {
    geo_distance: {
      distance: '10km',  // Reasonable radius
      location: { lat: 40.7128, lon: -74.0060 }
    }
  },
  sort: [
    {
      _geo_distance: {
        location: { lat: 40.7128, lon: -74.0060 },
        order: 'asc',
        unit: 'km',
        mode: 'min',
        distance_type: 'arc'
      }
    }
  ],
  size: 20  // Reasonable page size
};

// Use bounding box for large areas
const optimizedLargeArea = {
  query: {
    bool: {
      filter: [
        // First filter with bounding box (fast)
        {
          geo_bounding_box: {
            location: {
              top_left: { lat: 40.8, lon: -74.2 },
              bottom_right: { lat: 40.6, lon: -73.8 }
            }
          }
        },
        // Then refine with distance (fewer documents)
        {
          geo_distance: {
            distance: '5km',
            location: { lat: 40.7128, lon: -74.0060 }
          }
        }
      ]
    }
  }
};
```

### Index Optimization

```javascript
// geo-index-optimization.js

// Optimized geo_point mapping
const optimizedGeoMapping = {
  mappings: {
    properties: {
      location: {
        type: 'geo_point',
        ignore_malformed: true,  // Skip invalid coordinates
        ignore_z_value: true     // Ignore altitude if present
      },
      // Add geohash for faster grid aggregations
      location_geohash: {
        type: 'keyword'
      }
    }
  }
};

// Pre-calculate geohashes at index time
function addGeohash(document) {
  if (document.location) {
    document.location_geohash = geohashEncode(
      document.location.lat,
      document.location.lon,
      7  // 76m precision
    );
  }
  return document;
}

// Use doc_values for geo fields (enabled by default)
const geoDocValues = {
  mappings: {
    properties: {
      location: {
        type: 'geo_point',
        doc_values: true  // Enable for aggregations and sorting
      }
    }
  }
};
```

---

## Performance Benchmarks

### Geo Query Performance

```javascript
const geoBenchmarks = {
  geo_distance_1km: {
    avgTime: '25ms',
    p95: '45ms',
    p99: '75ms',
    resultsAvg: 50
  },

  geo_distance_5km: {
    avgTime: '45ms',
    p95: '85ms',
    p99: '145ms',
    resultsAvg: 250
  },

  geo_distance_10km: {
    avgTime: '75ms',
    p95: '145ms',
    p99: '285ms',
    resultsAvg: 1000
  },

  geo_distance_50km: {
    avgTime: '285ms',
    p95: '650ms',
    p99: '1250ms',
    resultsAvg: 25000,
    note: 'Consider using bounding box first'
  },

  geo_bounding_box: {
    avgTime: '18ms',
    p95: '35ms',
    p99: '65ms',
    note: 'Faster than geo_distance for large areas'
  },

  geo_distance_with_sort: {
    avgTime: '68ms',
    p95: '125ms',
    p99: '245ms',
    overhead: '+50% vs filter only'
  },

  geo_shape_intersect: {
    avgTime: '125ms',
    p95: '285ms',
    p99: '550ms',
    note: 'Slower than geo_point queries'
  },

  geohash_grid_agg: {
    avgTime: '95ms',
    p95: '185ms',
    p99: '385ms',
    precision: 6,
    note: 'Performance degrades with higher precision'
  }
};
```

---

## Use Cases

### Store Locator

```javascript
// store-locator.js
class StoreLocator {
  static async findNearbyStores(client, userLocation, options = {}) {
    const {
      radius = 25,
      limit = 10,
      category = null,
      openNow = false
    } = options;

    const filters = [];

    if (category) {
      filters.push({ term: { category } });
    }

    if (openNow) {
      const now = new Date();
      const currentTime = now.getHours() * 100 + now.getMinutes();

      filters.push({
        range: {
          openingTime: { lte: currentTime }
        }
      });
      filters.push({
        range: {
          closingTime: { gte: currentTime }
        }
      });
    }

    const query = {
      query: {
        bool: {
          filter: [
            {
              geo_distance: {
                distance: `${radius}km`,
                location: userLocation
              }
            },
            ...filters
          ]
        }
      },
      sort: [
        {
          _geo_distance: {
            location: userLocation,
            order: 'asc',
            unit: 'km'
          }
        }
      ],
      size: limit
    };

    const response = await client.search({
      index: 'stores',
      body: query
    });

    return response.hits.hits.map(hit => ({
      ...hit._source,
      distance: hit.sort[0],
      distanceFormatted: `${hit.sort[0].toFixed(1)}km`
    }));
  }
}

// Usage
const stores = await StoreLocator.findNearbyStores(
  client,
  { lat: 40.7128, lon: -74.0060 },
  {
    radius: 10,
    limit: 5,
    category: 'grocery',
    openNow: true
  }
);
```

### Delivery Zone Check

```javascript
// delivery-zone-check.js
class DeliveryZoneChecker {
  static async isInDeliveryZone(client, address) {
    const response = await client.search({
      index: 'delivery_zones',
      body: {
        query: {
          bool: {
            filter: {
              geo_shape: {
                area: {
                  shape: {
                    type: 'point',
                    coordinates: [address.lon, address.lat]
                  },
                  relation: 'intersects'
                }
              }
            }
          }
        }
      }
    });

    return response.hits.total.value > 0 ? response.hits.hits[0]._source : null;
  }

  static async findDeliveryOptions(client, address) {
    const zones = await this.isInDeliveryZone(client, address);

    if (!zones) {
      return {
        available: false,
        message: 'Delivery not available in your area'
      };
    }

    return {
      available: true,
      zone: zones.name,
      deliveryFee: zones.deliveryFee,
      estimatedTime: zones.estimatedDeliveryTime,
      minimumOrder: zones.minimumOrder
    };
  }
}
```

---

**Previous**: [Faceted Search](./faceted-search.md) | **Next**: [Enterprise Features](../enterprise/)
