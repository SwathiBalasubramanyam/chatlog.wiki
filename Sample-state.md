```
{
	entities: {
        currentUser: {
            user_id: 1,
            allWorkspaces: [1,2],
            currentWorkspaceId: 1,
            currentChannelId: 2,
            allChannelsForWorkspace: [1,2,3]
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
        workspaceUsers: {
            1: {
                id: 1,
                user_id: 1,
                workspace_id: 1,
                title: "Title of user w.r.t workspace",
                status: "Vacationing",
                role: "owner",
                email: "",
                full_name: "",
                displayName: "",
                aboutMe: "",
                namePronunciation: ""

            },
            2: {
                id: 2,
                user_id: 2,
                workspace_id: 1,
                title: "Title of user w.r.t workspace",
                status: "Vacationing"
                role: "owner",
                email: "",
                full_name: "",
                displayName: "",
                aboutMe: "",
                namePronunciation: ""
            },
            3: {
                id: 3,
                user_id: 3,
                workspace_id: 1,
                title: "Title of user w.r.t workspace",
                status: "Vacationing"
                role: "owner",
                email: "",
                full_name: "",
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
                members: {
                    1: {
                        id: 1,
                        role: "owner"
                    },
                    2: {
                        id: 2,
                        role: "admin"
                    },
                    3: {
                        id: 3,
                        role: "member"
                    }
                },
                messages: [1,2,3]
            },
            2: {
                id: 2,
                ownerId: 1,
                workSpaceId: 1,
                name: "random",
                description: "This channel is for... well, everything else. It’s a place for team jokes, spur-of-the-moment ideas, and funny GIFs. Go wild!",
                members: {
                    1: {
                        id: 1,
                        role: "owner"
                    },
                    2: {
                        id: 2,
                        role: "admin"
                    },
                    3: {
                        id: 3,
                        role: "member"
                    }
                },
                messages: [4,5]
            },
            3: {
                id: 2,
                ownerId: 2,
                workSpaceId: 1,
                name: "project chatLog",
                description: "This channel is to discuss progress on chatLog",
                members: members: {
                    1: {
                        id: 1,
                        role: "owner"
                    },
                    3: {
                        id: 3,
                        role: "member"
                    }
                },
                messages: []
            }
        },
        messages : {
            1: {
                id: 1,
                context: "Hello all",
                senderId: 1,
                type: channelMessage/directMessage/threadMessage,
                recepientId: 2/null,
                channelId: 1,
                messageId: null
            }
        }
	},
	session: {
		currentUserId: 1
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
}

```