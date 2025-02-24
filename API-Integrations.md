## Aplus

Ossi contains integration with the [A+ system](https://github.com/apluslms/a-plus), also developed and used at Aalto, to allow teachers to easily import the results of students from A+ with minimal effort.

This integration is implemented in Ossi by using the A+ API. At the suggestion of the developers of A+, authentication to A+ is handled by asking the users of Ossi to manually provide their A+ API token. The API token is stored in `localStorage` and is temporarily sent to the Ossi server in an authorization header to make requests to A+.

The A+ API does not have explicit documentation, but by logging in to A+ and opening the [API URL](https://plus.cs.aalto.fi/api/v2), you may navigate through the different endpoints and inspect what kind of data they return. The data formats of the endpoints used by Ossi, as far as they are relevant, are defined in the file [`server/src/types/aplus.ts`](https://github.com/aalto-grades/aalto-grades/blob/dev/server/src/types/aplus.ts).

By default, Ossi connects to Aalto's production version of A+ at https://plus.cs.aalto.fi. For testing or development purposes, if you want to use a different instance of A+, change the backend environment variable `APLUS_API_URL` from `https://plus.cs.aalto.fi/api/v2` to the equivalent path in the instance of your choice.

### Dataflow

In practice, fetching results from A+ is handled in two steps. First, by establishing a link between a course task in Ossi and a resource in A+, and then fetching students' results from the A+ resource. These links are called **A+ grade sources**, or simply grade sources.

Courses in Ossi are not connected to courses in A+, only course tasks are. You may establish links to resources in several different A+ courses in a single Ossi course. So the first step of creating grade sources is to determine which A+ course to use. This is done by fetching the list of A+ courses in which the teacher has a staff role. Note that as a result, for development purposes you must also be staff in an A+ course. If you are not, you may ask to be added as staff to the [A+ manual course](https://plus.cs.aalto.fi/aplus-manual/master/).

Once the A+ course has been selected, the exercise structure of the A+ course is fetched. This includes all of the modules, individual exercises, and exercise difficulty levels in the A+ course. A grade source may point to any one of these resources or only the course itself to fetch the full point totals of students for the course. Once the specific resource is selected, the grade source can be created.

Finally, the results of the students can be fetched to Ossi. This is done by fetching a list of all of the points each student has received in the A+ course and then selecting the points corresponding to the resource in the grade source. For instance, if the grade source points to module 1, the points of the students for module 1 are stored in Ossi in the course task which has the source. If results are fetched multiple times, the old results stored in Ossi are updated instead of adding new grade instances.

## Sisu

Ossi integrates with [Sisu](https://sisu.aalto.fi) to enable searching for and importing course information.

This integration is implemented in Ossi server using the [Aalto API Gateway](https://3scale.apps.ocp4.aalto.fi/). The Sisu courses API documentation for Aalto users is available [here](https://3scale.apps.ocp4.aalto.fi/docs/swagger/open_courses_sisu). Using this service requires registering a separate account (different from an Aalto account) and generating an API key. This key must be assigned to the environment variable `AALTO_GRADES_SISU_API_TOKEN` on the server.

The data formats of the endpoints used by Ossi, as far as they are relevant, are defined in the file [`common/types/sisu.ts`](https://github.com/aalto-grades/aalto-grades/blob/dev/common/types/sisu.ts). The Ossi backend returns the Sisu API successful response body without any modifications. Error responses are formatted to match the standard Ossi error response style.

By default, Ossi connects to Aalto's production version of the Sisu courses API at `https://course.api.aalto.fi:443/api/sisu/v1`.

For development purposes, if the environment variable `AALTO_GRADES_SISU_API_TOKEN` is not set (i.e., left as default), the server will always return the same mocked data to the client, regardless of the search keywords used.
