store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData,
      },
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
    userSpots: {
      spotData: {
       Owner: {
        ownerData,
      },
     },
    },
  },
  reviews: {
    spot: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    },
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
    },
  },