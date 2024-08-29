Aalto Grades contains integration with the [A+ system](https://github.com/apluslms/a-plus), also developed and used at Aalto, to allow teachers to easily import the results of students from A+ with minimal effort.

This integration is implemented in Aalto Grades by using the A+ API. At the suggestion of the developers of A+, authentication to A+ is handled by asking the users of Aalto Grades to manually provide their A+ API token. The API token is stored in `localStorage` and is temporarily sent to the Aalto Grades server in an authorization header to make requests to A+.

The A+ API does not have explicit documentation, but by logging in to A+ and opening the [API URL](https://plus.cs.aalto.fi/api/v2), you may navigate through the different endpoints and inspect what kind of data they return. The data formats of the endpoints used by Aalto Grades, as far as they are relevant, are defined in the file [`server/src/types/aplus.ts`](https://github.com/aalto-grades/aalto-grades/blob/dev/server/src/types/aplus.ts).

By default, Aalto Grades connects to Aalto's production version of A+ at https://plus.cs.aalto.fi. For testing or development purposes, if you want to use a different instance of A+, change the backend environment variable `APLUS_API_URL` from `https://plus.cs.aalto.fi/api/v2` to the equivalent path in the instance of your choice.

## Dataflow

In practice, fetching results from A+ is handled in two steps. First, by establishing a link between a course task in Aalto Grades and a resource in A+, and then fetching students' results from the A+ resource. These links are called **A+ grade sources**, or simply grade sources.

Courses in Aalto Grades are not connected to courses in A+, only course tasks are. You may establish links to resources in several different A+ courses in a single Aalto Grades course. So the first step of creating grade sources is to determine which A+ course to use. This is done by fetching the list of A+ courses in which the teacher has a staff role. Note that as a result, for development purposes you must also be staff in an A+ course. If you are not, you may ask to be added as staff to the [A+ manual course](https://plus.cs.aalto.fi/aplus-manual/master/).

Once the A+ course has been selected, the exercise structure of the A+ course is fetched. This includes all of the modules, individual exercises, and exercise difficulty levels in the A+ course. A grade source may point to any one of these resources or only the course itself to fetch the full point totals of students for the course. Once the specific resource is selected, the grade source can be created.

Finally, the results of the students can be fetched to Aalto Grades. This is done by fetching a list of all of the points each student has received in the A+ course and then selecting the points corresponding to the resource in the grade source. For instance, if the grade source points to module 1, the points of the students for module 1 are stored in Aalto Grades in the course task which has the source. If results are fetched multiple times, the old results stored in Aalto Grades are updated instead of adding new grade instances.