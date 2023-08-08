```js
store = {
  session: {},
  courses: {
    singleCouse: { ...courseData },
    departmentCourses: { 
      [courseId]: {
        ...courseData
      }
    },
    allCourses: {
      [department]: { 
        [courseId]: {
          ...courseData
        },
      },
    },
  },
  cart: { 
    [courseId]: { ...selectCourseData }
  },
};
```