
`import { getServerSession } from "next-auth";`
`import { authOptions } from "@/lib/auth";`

`const session = await getServerSession(authOptions);`

<pre>{JSON.stringify(session)}</pre>