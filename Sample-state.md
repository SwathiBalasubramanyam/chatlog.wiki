```{
	entities: {
        currentUser: {
            id: 1,
            workspacesForUser: [1,2],
            currentWorkspaceId: 1,
            currentChannelId: 2,
            channelsForWorkspace: [1,2,3]
        }
		workspaces: {
            1: {
                id: 1,
                name: "",
                url: "",
                workspaceIcon: "",
                owner: true/false
            },
            2: {
                id: 4,
                name: "",
                url: "",
                workSpaceIcon: "",
                owner: true/false
            }
        },
        workspaceMembers: {
            1: {
                id: 1,
                memberId: 1,
                workspaceId: 1,
                title: "Title of user w.r.t workspace",
                status: "Vacationing",
                role: "admin",
                email: "",
                fullName: "",
                displayName: "",
                aboutMe: "",
                namePronunciation: ""

            },
            2: {
                id: 2,
                memberId: 2,
                workspaceId: 1,
                title: "Title of user w.r.t workspace",
                status: "Vacationing"
                role: "member",
                email: "",
                fullName: "",
                displayName: "",
                aboutMe: "",
                namePronunciation: ""
            },
            3: {
                id: 3,
                memberId: 3,
                workspaceId: 1,
                title: "Title of user w.r.t workspace",
                status: "Vacationing"
                role: "member",
                email: "",
                fullName: "",
                displayName: "",
                aboutMe: "",
                namePronunciation: ""
            }
        }
		channels: {
            1: {
                id: 1,
                ownerId: 1,
                workSpaceId: 1,
                name: "general",
                description: "This channel is for team-wide communication and announcements. All team members are in this channel.",
                members: [1,2,3],
                messages: [1,2,3]
            },
            2: {
                id: 2,
                ownerId: 1,
                workSpaceId: 1,
                name: "random",
                description: "This channel is for... well, everything else. It’s a place for team jokes, spur-of-the-moment ideas, and funny GIFs. Go wild!",
                members: [1,2,3],
                messages: [4,5]
            },
            3: {
                id: 2,
                ownerId: 2,
                workSpaceId: 1,
                name: "project chatLog",
                description: "This channel is to discuss progress on chatLog",
                members: [1,3],
                messages: []
            }
        },
        messages : {
            1: {
                id: 1,
                context: "Hello all",
                ownerId: 1,
                channelId: 1,
                messageId: null
            }
        }
	},
	session: {
		user: userObject
	},
	ui: {
		modalOpen: true/false,
        loading: true/false
	},
	errors: {
		userErrors: [],
		sessionErrors: [],
		postErrors: []
	}
}```