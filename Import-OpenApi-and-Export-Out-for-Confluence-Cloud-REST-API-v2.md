
The Confluence Cloud REST API v2 from https://dac-static.atlassian.com/cloud/confluence/openapi-v2.v3.json?_v=1.7376.0-0.1309.0
(Note code is not perfect but a test.  real reference is at https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-like/#api-group-like )
- Interface Classes
  - AttachmentSingle ( : IAttachmentSingle ) 
    - Id string 
    - Status string 
    - Title string 
    - CreatedAt string 
    - PageId string 
    - BlogPostId string 
    - CustomContentId string 
    - MediaType string 
    - MediaTypeDescription string 
    - Comment string 
    - FileId string 
    - FileSize int 
    - WebuiLink string 
    - DownloadLink string 
    - Version IVersion 
    - Labels ILabels 
    - Properties IProperties 
    - Operations IOperations 
    - Versions IVersions 
    - _links I_links 


  - AttachmentBulk ( : IAttachmentBulk ) 
    - Id string 
    - Status string 
    - Title string 
    - CreatedAt string 
    - PageId string 
    - BlogPostId string 
    - CustomContentId string 
    - MediaType string 
    - MediaTypeDescription string 
    - Comment string 
    - FileId string 
    - FileSize int 
    - WebuiLink string 
    - DownloadLink string 
    - Version IVersion 
    - _links I_links 


  - BlogPostSingle ( : IBlogPostSingle ) 
    - Id string 
    - Status string 
    - Title string 
    - SpaceId string 
    - AuthorId string 
    - CreatedAt string 
    - Version IVersion 
    - Body IBody 
    - Labels ILabels 
    - Properties IProperties 
    - Operations IOperations 
    - Likes ILikes 
    - Versions IVersions 
    - IsFavoritedByCurrentUser boolean 
    - _links I_links 


  - BlogPostBulk ( : IBlogPostBulk ) 
    - Id string 
    - Status string 
    - Title string 
    - SpaceId string 
    - AuthorId string 
    - CreatedAt string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - TaskBodySingle ( : ITaskBodySingle ) 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 


  - BodySingle ( : IBodySingle ) 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 
    - View IView 


  - BodyBulk ( : IBodyBulk ) 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 


  - BodyType ( : IBodyType ) 
    - Representation string 
    - Value string 


  - PrimaryBodyRepresentation ( : IPrimaryBodyRepresentation ) 


  - PrimaryBodyRepresentationSingle ( : IPrimaryBodyRepresentationSingle ) 


  - CustomContentBodyRepresentation ( : ICustomContentBodyRepresentation ) 


  - CustomContentBodyRepresentationSingle ( : ICustomContentBodyRepresentationSingle ) 


  - SpaceDescriptionBodyRepresentation ( : ISpaceDescriptionBodyRepresentation ) 


  - ContentIdToContentTypeResponse ( : IContentIdToContentTypeResponse ) 
    - Results IResults 


  - ContentStatus ( : IContentStatus ) 


  - BlogPostContentStatus ( : IBlogPostContentStatus ) 


  - OnlyArchivedAndCurrentContentStatus ( : IOnlyArchivedAndCurrentContentStatus ) 


  - ContentProperty ( : IContentProperty ) 
    - Id string 
    - Key string 
    - Value IValue 
    - Version IVersion 


  - ContentPropertyCreateRequest ( : IContentPropertyCreateRequest ) 
    - Key string 
    - Value IValue 


  - ContentPropertyUpdateRequest ( : IContentPropertyUpdateRequest ) 
    - Key string 
    - Value IValue 
    - Version IVersion 


  - CustomContentSingle ( : ICustomContentSingle ) 
    - Id string 
    - Type string 
    - Status string 
    - Title string 
    - SpaceId string 
    - PageId string 
    - BlogPostId string 
    - CustomContentId string 
    - AuthorId string 
    - CreatedAt string 
    - Version IVersion 
    - Labels ILabels 
    - Properties IProperties 
    - Operations IOperations 
    - Versions IVersions 
    - Body IBody 
    - _links I_links 


  - CustomContentBulk ( : ICustomContentBulk ) 
    - Id string 
    - Type string 
    - Status string 
    - Title string 
    - SpaceId string 
    - PageId string 
    - BlogPostId string 
    - CustomContentId string 
    - AuthorId string 
    - CreatedAt string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - CustomContentBodySingle ( : ICustomContentBodySingle ) 
    - Raw IRaw 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 
    - View IView 


  - CustomContentBodyBulk ( : ICustomContentBodyBulk ) 
    - Raw IRaw 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 


  - DetailedVersion ( : IDetailedVersion ) 
    - Number int 
    - AuthorId string 
    - Message string 
    - CreatedAt string 
    - MinorEdit boolean 
    - ContentTypeModified boolean 
    - Collaborators string[] 
    - PrevVersion int 
    - NextVersion int 


  - Label ( : ILabel ) 
    - Id string 
    - Name string 
    - Prefix string 


  - Like ( : ILike ) 
    - AccountId string 


  - Operation ( : IOperation ) 
    - Operation string 
    - TargetType string 


  - PermittedOperationsResponse ( : IPermittedOperationsResponse ) 
    - Operations string[] 


  - PageSingle ( : IPageSingle ) 
    - Id string 
    - Status string 
    - Title string 
    - SpaceId string 
    - ParentId string 
    - ParentType string 
    - Position int 
    - AuthorId string 
    - OwnerId string 
    - LastOwnerId string 
    - CreatedAt string 
    - Version IVersion 
    - Body IBody 
    - Labels ILabels 
    - Properties IProperties 
    - Operations IOperations 
    - Likes ILikes 
    - Versions IVersions 
    - IsFavoritedByCurrentUser boolean 
    - _links I_links 


  - PageBulk ( : IPageBulk ) 
    - Id string 
    - Status string 
    - Title string 
    - SpaceId string 
    - ParentId string 
    - ParentType string 
    - Position int 
    - AuthorId string 
    - OwnerId string 
    - LastOwnerId string 
    - CreatedAt string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - ParentContentType ( : IParentContentType ) 


  - PageBodyWrite ( : IPageBodyWrite ) 
    - Representation string 
    - Value string 


  - PageNestedBodyWrite ( : IPageNestedBodyWrite ) 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 
    - Wiki IWiki 


  - BlogPostBodyWrite ( : IBlogPostBodyWrite ) 
    - Representation string 
    - Value string 


  - BlogPostNestedBodyWrite ( : IBlogPostNestedBodyWrite ) 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 
    - Wiki IWiki 


  - CommentBodyWrite ( : ICommentBodyWrite ) 
    - Representation string 
    - Value string 


  - CommentNestedBodyWrite ( : ICommentNestedBodyWrite ) 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 
    - Wiki IWiki 


  - CustomContentBodyWrite ( : ICustomContentBodyWrite ) 
    - Representation string 
    - Value string 


  - CustomContentNestedBodyWrite ( : ICustomContentNestedBodyWrite ) 
    - Storage IStorage 
    - Atlas_doc_format IAtlas_doc_format 
    - Raw IRaw 


  - ChildPage ( : IChildPage ) 
    - Id string 
    - Status string 
    - Title string 
    - SpaceId string 
    - ChildPosition int 


  - ChildCustomContent ( : IChildCustomContent ) 
    - Id string 
    - Status string 
    - Title string 
    - Type string 
    - SpaceId string 


  - WhiteboardSingle ( : IWhiteboardSingle ) 
    - Id string 
    - Type string 
    - Status string 
    - Title string 
    - ParentId string 
    - ParentType string 
    - Position int 
    - AuthorId string 
    - OwnerId string 
    - CreatedAt string 
    - Version IVersion 
    - _links I_links 


  - DatabaseSingle ( : IDatabaseSingle ) 
    - Id string 
    - Type string 
    - Status string 
    - Title string 
    - ParentId string 
    - ParentType string 
    - Position int 
    - AuthorId string 
    - OwnerId string 
    - CreatedAt string 
    - Version IVersion 
    - _links I_links 


  - SmartLinkSingle ( : ISmartLinkSingle ) 
    - Id string 
    - Type string 
    - Status string 
    - Title string 
    - ParentId string 
    - ParentType string 
    - Position int 
    - AuthorId string 
    - OwnerId string 
    - CreatedAt string 
    - Version IVersion 
    - _links I_links 


  - Ancestor ( : IAncestor ) 
    - Id string 
    - Type string 


  - AncestorType ( : IAncestorType ) 


  - SpaceSingle ( : ISpaceSingle ) 
    - Id string 
    - Key string 
    - Name string 
    - Type string 
    - Status string 
    - AuthorId string 
    - CreatedAt string 
    - HomepageId string 
    - Description IDescription 
    - Icon IIcon 
    - Labels ILabels 
    - Properties IProperties 
    - Operations IOperations 
    - Permissions IPermissions 
    - _links I_links 


  - SpaceBulk ( : ISpaceBulk ) 
    - Id string 
    - Key string 
    - Name string 
    - Type string 
    - Status string 
    - AuthorId string 
    - CreatedAt string 
    - HomepageId string 
    - Description IDescription 
    - Icon IIcon 
    - _links I_links 


  - SpaceDescription ( : ISpaceDescription ) 
    - Plain IPlain 
    - View IView 


  - SpaceIcon ( : ISpaceIcon ) 
    - Path string 
    - ApiDownloadLink string 


  - SpacePermission ( : ISpacePermission ) 
    - Id string 
    - Principal IPrincipal 
    - Operation IOperation 


  - SpaceProperty ( : ISpaceProperty ) 
    - Id string 
    - Key string 
    - Value IValue 
    - CreatedAt string 
    - CreatedBy string 
    - Version IVersion 


  - SpacePropertyCreateRequest ( : ISpacePropertyCreateRequest ) 
    - Key string 
    - Value IValue 


  - SpacePropertyUpdateRequest ( : ISpacePropertyUpdateRequest ) 
    - Key string 
    - Value IValue 
    - Version IVersion 


  - SpaceType ( : ISpaceType ) 


  - SpaceStatus ( : ISpaceStatus ) 


  - Task ( : ITask ) 
    - Id string 
    - LocalId string 
    - SpaceId string 
    - PageId string 
    - BlogPostId string 
    - Status string 
    - Body IBody 
    - CreatedBy string 
    - AssignedTo string 
    - CompletedBy string 
    - CreatedAt string 
    - UpdatedAt string 
    - DueAt string 
    - CompletedAt string 


  - AccountType ( : IAccountType ) 


  - AccountStatus ( : IAccountStatus ) 


  - Icon ( : IIcon ) 
    - Path string 
    - IsDefault boolean 


  - User ( : IUser ) 
    - DisplayName string 
    - TimeZone string 
    - PersonalSpaceId string 
    - IsExternalCollaborator boolean 
    - AccountStatus string 
    - AccountId string 
    - Email string 
    - AccountType string 
    - PublicName string 
    - ProfilePicture IProfilePicture 


  - Version ( : IVersion ) 
    - CreatedAt string 
    - Message string 
    - Number int 
    - MinorEdit boolean 
    - AuthorId string 


  - AttachmentVersion ( : IAttachmentVersion ) 
    - CreatedAt string 
    - Message string 
    - Number int 
    - MinorEdit boolean 
    - AuthorId string 
    - Attachment IAttachment 


  - BlogPostVersion ( : IBlogPostVersion ) 
    - CreatedAt string 
    - Message string 
    - Number int 
    - MinorEdit boolean 
    - AuthorId string 
    - Blogpost IBlogpost 


  - PageVersion ( : IPageVersion ) 
    - CreatedAt string 
    - Message string 
    - Number int 
    - MinorEdit boolean 
    - AuthorId string 
    - Page IPage 


  - CustomContentVersion ( : ICustomContentVersion ) 
    - CreatedAt string 
    - Message string 
    - Number int 
    - MinorEdit boolean 
    - AuthorId string 
    - Custom ICustom 


  - CommentVersion ( : ICommentVersion ) 
    - CreatedAt string 
    - Message string 
    - Number int 
    - MinorEdit boolean 
    - AuthorId string 
    - Comment IComment 


  - VersionedEntity ( : IVersionedEntity ) 
    - Title string 
    - Id string 
    - Body IBody 


  - AttachmentSortOrder ( : IAttachmentSortOrder ) 


  - BlogPostSortOrder ( : IBlogPostSortOrder ) 


  - CommentSortOrder ( : ICommentSortOrder ) 


  - ContentPropertySortOrder ( : IContentPropertySortOrder ) 


  - LabelSortOrder ( : ILabelSortOrder ) 


  - ChildPageSortOrder ( : IChildPageSortOrder ) 


  - ChildCustomContentSortOrder ( : IChildCustomContentSortOrder ) 


  - CustomContentSortOrder ( : ICustomContentSortOrder ) 


  - PageSortOrder ( : IPageSortOrder ) 


  - SpaceSortOrder ( : ISpaceSortOrder ) 


  - VersionSortOrder ( : IVersionSortOrder ) 


  - InlineCommentResolutionStatus ( : IInlineCommentResolutionStatus ) 


  - InlineCommentProperties ( : IInlineCommentProperties ) 
    - InlineMarkerRef string 
    - InlineOriginalSelection string 
    - Inline-marker-ref string 
    - Inline-original-selection string 


  - PageCommentModel ( : IPageCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - PageId string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - PageInlineCommentModel ( : IPageInlineCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - PageId string 
    - Version IVersion 
    - Body IBody 
    - ResolutionStatus string 
    - Properties IProperties 
    - _links I_links 


  - BlogPostCommentModel ( : IBlogPostCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - BlogPostId string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - BlogPostInlineCommentModel ( : IBlogPostInlineCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - BlogPostId string 
    - Version IVersion 
    - Body IBody 
    - ResolutionStatus string 
    - Properties IProperties 
    - _links I_links 


  - ChildrenCommentModel ( : IChildrenCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - ParentCommentId string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - InlineCommentChildrenModel ( : IInlineCommentChildrenModel ) 
    - Id string 
    - Status string 
    - Title string 
    - ParentCommentId string 
    - Version IVersion 
    - Body IBody 
    - ResolutionStatus string 
    - Properties IProperties 
    - _links I_links 


  - AttachmentCommentModel ( : IAttachmentCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - AttachmentId string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - CustomContentCommentModel ( : ICustomContentCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - CustomContentId string 
    - Version IVersion 
    - Body IBody 
    - _links I_links 


  - FooterCommentModel ( : IFooterCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - BlogPostId string 
    - PageId string 
    - AttachmentId string 
    - CustomContentId string 
    - ParentCommentId string 
    - Version IVersion 
    - Properties IProperties 
    - Operations IOperations 
    - Likes ILikes 
    - Versions IVersions 
    - Body IBody 
    - _links I_links 


  - InlineCommentModel ( : IInlineCommentModel ) 
    - Id string 
    - Status string 
    - Title string 
    - BlogPostId string 
    - PageId string 
    - ParentCommentId string 
    - Version IVersion 
    - Body IBody 
    - ResolutionLastModifierId string 
    - ResolutionLastModifiedAt string 
    - ResolutionStatus string 
    - Properties IProperties 
    - Operations IOperations 
    - Likes ILikes 
    - Versions IVersions 
    - _links I_links 


  - CreateFooterCommentModel ( : ICreateFooterCommentModel ) 
    - BlogPostId string 
    - PageId string 
    - ParentCommentId string 
    - AttachmentId string 
    - CustomContentId string 
    - Body IBody 


  - CreateInlineCommentModel ( : ICreateInlineCommentModel ) 
    - BlogPostId string 
    - PageId string 
    - ParentCommentId string 
    - Body IBody 
    - InlineCommentProperties IInlineCommentProperties 


  - UpdateFooterCommentModel ( : IUpdateFooterCommentModel ) 
    - Version IVersion 
    - Body IBody 


  - UpdateInlineCommentModel ( : IUpdateInlineCommentModel ) 
    - Version IVersion 
    - Body IBody 
    - Resolved boolean 


  - AbstractPageLinks ( : IAbstractPageLinks ) 
    - Webui string 
    - Editui string 
    - Tinyui string 


  - AttachmentLinks ( : IAttachmentLinks ) 
    - Webui string 
    - Download string 


  - CustomContentLinks ( : ICustomContentLinks ) 
    - Webui string 


  - CommentLinks ( : ICommentLinks ) 
    - Webui string 


  - DatabaseLinks ( : IDatabaseLinks ) 
    - Webui string 


  - SmartLinkLinks ( : ISmartLinkLinks ) 
    - Webui string 


  - SpaceLinks ( : ISpaceLinks ) 
    - Webui string 


  - WhiteboardLinks ( : IWhiteboardLinks ) 
    - Webui string 
    - Editui string 


  - DataPolicyMetadata ( : IDataPolicyMetadata ) 
    - AnyContentBlocked boolean 


  - DataPolicySpace ( : IDataPolicySpace ) 
    - Id string 
    - Key string 
    - Name string 
    - Description IDescription 
    - DataPolicy IDataPolicy 
    - Icon IIcon 
    - _links I_links 


  - OptionalFieldMeta ( : IOptionalFieldMeta ) 
    - HasMore boolean 
    - Cursor string 


  - OptionalFieldLinks ( : IOptionalFieldLinks ) 
    - Self string 


  - MultiEntityLinks ( : IMultiEntityLinks ) 
    - Next string 
    - Base string 


  - ClassificationLevel ( : IClassificationLevel ) 
    - Id string 
    - Status string 
    - Order number 
    - Name string 
    - Description string 
    - Guideline string 
    - Color string 


  - ClassificationLevelColor ( : IClassificationLevelColor ) 


  - ClassificationLevelStatus ( : IClassificationLevelStatus ) 


- Interface Controllers
- Attachment
    - Get /attachments
      - Description: Get attachments
      - Summary: Returns all attachments. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

  - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the container of the attachment.       - Parameters:
        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Status (Status[]) from Query
          - Description: Filter the results to attachments based on their status. By default, `current` and `archived` are used.

        - MediaType (string) from Query
          - Description: Filters on the mediaType of attachments. Only one may be specified.

        - Filename (string) from Query
          - Description: Filters on the file-name of attachments. Only one may be specified.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /attachments/{id}
      - Description: Get attachment by id
      - Summary: Returns a specific attachment.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the attachment's container.
      - Parameters:
        - Id (string) from Route
          - Description: The ID of the attachment to be returned. If you don't know the attachment's ID, use Get attachments for page/blogpost/custom content.

        - Version (int) from Query
          - Description: Allows you to retrieve a previously published version. Specify the previous version's number to retrieve its details.

        - Includelabels (boolean) from Query
          - Description: Includes labels associated with this attachment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeproperties (boolean) from Query
          - Description: Includes content properties associated with this attachment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeoperations (boolean) from Query
          - Description: Includes operations associated with this attachment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversions (boolean) from Query
          - Description: Includes versions associated with this attachment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversion (boolean) from Query
          - Description: Includes the current version associated with this attachment in the response.
By default this is included and can be omitted by setting the value to `false`.

      - Returns: ActionResult
    - Delete /attachments/{id}
      - Description: Delete attachment
      - Summary: Delete an attachment by id.

Deleting an attachment moves the attachment to the trash, where it can be restored later. To permanently delete an attachment (or "purge" it),
the endpoint must be called on a **trashed** attachment with the following param `purge=true`.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the container of the attachment.
Permission to delete attachments in the space.
Permission to administer the space (if attempting to purge).
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the attachment to be deleted.

        - Purge (boolean) from Query
          - Description: If attempting to purge the attachment.

      - Returns: ActionResult

- Label
    - Get /attachments/{id}/labels
      - Description: Get labels for attachment
      - Summary: Returns the labels of specific attachment. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the parent content of the attachment and its corresponding space.
Only labels that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the attachment for which labels should be returned.

        - Prefix (string) from Query
          - Description: Filter the results to labels based on their prefix.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Operation
    - Get /attachments/{id}/operations
      - Description: Get permitted operations for attachment
      - Summary: Returns the permitted operations on specific attachment.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the parent content of the attachment and its corresponding space.
      - Parameters:
        - Id (string) from Route
          - Description: The ID of the attachment for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Content Properties
    - Get /attachments/{attachment-id}/properties
      - Description: Get content properties for attachment
      - Summary: Retrieves all Content Properties tied to a specified attachment.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the attachment.
      - Parameters:
        - Attachmentid (string) from Route
          - Description: The ID of the attachment for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /attachments/{attachment-id}/properties
      - Description: Create content property for attachment
      - Summary: Creates a new content property for an attachment.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to update the attachment.
      - Parameters:
        - Attachmentid (string) from Route
          - Description: The ID of the attachment to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /attachments/{attachment-id}/properties/{property-id}
      - Description: Get content property for attachment by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified attachment.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the attachment.
      - Parameters:
        - Attachmentid (string) from Route
          - Description: The ID of the attachment for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the content property to be returned

      - Returns: ActionResult<ContentProperty>
    - Put /attachments/{attachment-id}/properties/{property-id}
      - Description: Update content property for attachment by id
      - Summary: Update a content property for attachment by its id. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to edit the attachment.
      - Parameters:
        - Attachmentid (string) from Route
          - Description: The ID of the attachment the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /attachments/{attachment-id}/properties/{property-id}
      - Description: Delete content property for attachment by id
      - Summary: Deletes a content property for an attachment by its id. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to attachment the page.
      - Parameters:
        - Attachmentid (string) from Route
          - Description: The ID of the attachment the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Version
    - Get /attachments/{id}/versions
      - Description: Get attachment versions
      - Summary: Returns the versions of specific attachment.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the attachment and its corresponding space.
      - Parameters:
        - Id (string) from Route
          - Description: The ID of the attachment to be queried for its versions. If you don't know the attachment ID, use Get attachments and filter the results.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of versions per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult
    - Get /attachments/{attachment-id}/versions/{version-number}
      - Description: Get version details for attachment version
      - Summary: Retrieves version details for the specified attachment and version number.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the attachment.
      - Parameters:
        - Attachmentid (string) from Route
          - Description: The ID of the attachment for which version details should be returned.

        - Versionnumber (int) from Route
          - Description: The version number of the attachment to be returned.

      - Returns: ActionResult<DetailedVersion>

- Comment
    - Get /attachments/{id}/footer-comments
      - Description: Get attachment comments
      - Summary: Returns the comments of the specific attachment.
The number of results is limited by the `limit` parameter and additional results (if available) will be available through
the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the attachment and its corresponding containers.
      - Parameters:
        - Id (string) from Route
          - Description: The ID of the attachment for which comments should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Version (int) from Query
          - Description: Version number of the attachment to retrieve comments for. If no version provided, retrieves comments for the latest version.

      - Returns: ActionResult

- Blog Post
    - Get /blogposts
      - Description: Get blog posts
      - Summary: Returns all blog posts. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to access the Confluence site ('Can use' global permission).
Only blog posts that the user has permission to view will be returned.
      - Parameters:
        - Id (Id[]) from Query
          - Description: Filter the results based on blog post ids. Multiple blog post ids can be specified as a comma-separated list.

        - Spaceid (Spaceid[]) from Query
          - Description: Filter the results based on space ids. Multiple space ids can be specified as a comma-separated list.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Status (Status[]) from Query
          - Description: Filter the results to blog posts based on their status. By default, `current` is used.

        - Title (string) from Query
          - Description: Filter the results to blog posts based on their title.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of blog posts per result to return. If more results exist, use the `Link` response header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /blogposts
      - Description: Create blog post
      - Summary: Creates a new blog post in the space specified by the spaceId.

By default this will create the blog post as a non-draft, unless the status is specified as draft.
If creating a non-draft, the title must not be empty.

Currently only supports the storage representation specified in the body.representation enums below
      - Parameters:
        - Private (boolean) from Query
          - Description: The blog post will be private. Only the user who creates this blog post will have permission to view and edit one.

      - Returns: ActionResult
    - Get /blogposts/{id}
      - Description: Get blog post by id
      - Summary: Returns a specific blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post to be returned. If you don't know the blog post ID, use Get blog posts and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Getdraft (boolean) from Query
          - Description: Retrieve the draft version of this blog post.

        - Status (Status[]) from Query
          - Description: Filter the blog post being retrieved by its status.

        - Version (int) from Query
          - Description: Allows you to retrieve a previously published version. Specify the previous version's number to retrieve its details.

        - Includelabels (boolean) from Query
          - Description: Includes labels associated with this blog post in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeproperties (boolean) from Query
          - Description: Includes content properties associated with this blog post in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeoperations (boolean) from Query
          - Description: Includes operations associated with this blog post in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includelikes (boolean) from Query
          - Description: Includes likes associated with this blog post in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversions (boolean) from Query
          - Description: Includes versions associated with this blog post in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversion (boolean) from Query
          - Description: Includes the current version associated with this blog post in the response.
By default this is included and can be omitted by setting the value to `false`.

        - Includefavoritedbycurrentuserstatus (boolean) from Query
          - Description: Includes whether this blog post has been favorited by the current user.

      - Returns: ActionResult
    - Put /blogposts/{id}
      - Description: Update blog post
      - Summary: Update a blog post by id.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the blog post and its corresponding space. Permission to update blog posts in the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post to be updated. If you don't know the blog post ID, use Get Blog Posts and filter the results.

      - Returns: ActionResult
    - Delete /blogposts/{id}
      - Description: Delete blog post
      - Summary: Delete a blog post by id.

By default this will delete blog posts that are non-drafts. To delete a blog post that is a draft, the endpoint must be called on a 
draft with the following param `draft=true`. Discarded drafts are not sent to the trash and are permanently deleted.

Deleting a blog post that is not a draft moves the blog post to the trash, where it can be restored later.
To permanently delete a blog post (or "purge" it), the endpoint must be called on a **trashed** blog post with the following param `purge=true`.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the blog post and its corresponding space.
Permission to delete blog posts in the space.
Permission to administer the space (if attempting to purge).
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post to be deleted.

        - Purge (boolean) from Query
          - Description: If attempting to purge the blog post.

        - Draft (boolean) from Query
          - Description: If attempting to delete a blog post that is a draft.

      - Returns: ActionResult

- Attachment
    - Get /blogposts/{id}/attachments
      - Description: Get attachments for blog post
      - Summary: Returns the attachments of specific blog post. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which attachments should be returned.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Status (Status[]) from Query
          - Description: Filter the results to attachments based on their status. By default, `current` and `archived` are used.

        - MediaType (string) from Query
          - Description: Filters on the mediaType of attachments. Only one may be specified.

        - Filename (string) from Query
          - Description: Filters on the file-name of attachments. Only one may be specified.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Custom Content
    - Get /blogposts/{id}/custom-content
      - Description: Get custom content by type in blog post
      - Summary: Returns all custom content for a given type within a given blogpost. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the custom content, the container of the custom content (blog post), and the corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which custom content should be returned.

        - Type (string) from Query
          - Description: The type of custom content being requested. See: https://developer.atlassian.com/cloud/confluence/custom-content/ for additional details on custom content.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

Note: If the custom content body type is `storage`, the `storage` and `atlas_doc_format` body formats are able to be returned. If the custom content body type is `raw`, only the `raw` body format is able to be returned.

      - Returns: ActionResult

- Label
    - Get /blogposts/{id}/labels
      - Description: Get labels for blog post
      - Summary: Returns the labels of specific blog post. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the blog post and its corresponding space.
Only labels that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which labels should be returned.

        - Prefix (string) from Query
          - Description: Filter the results to labels based on their prefix.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Like
    - Get /blogposts/{id}/likes/count
      - Description: Get like count for blog post
      - Summary: Returns the count of likes of specific blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which like count should be returned.

      - Returns: ActionResult
    - Get /blogposts/{id}/likes/users
      - Description: Get account IDs of likes for blog post
      - Summary: Returns the account IDs of likes of specific blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which account IDs should be returned.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of account IDs per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Content Properties
    - Get /blogposts/{blogpost-id}/properties
      - Description: Get content properties for blog post
      - Summary: Retrieves all Content Properties tied to a specified blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the blog post.
      - Parameters:
        - Blogpostid (int) from Route
          - Description: The ID of the blog post for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /blogposts/{blogpost-id}/properties
      - Description: Create content property for blog post
      - Summary: Creates a new property for a blogpost.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to update the blog post.
      - Parameters:
        - Blogpostid (int) from Route
          - Description: The ID of the blog post to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /blogposts/{blogpost-id}/properties/{property-id}
      - Description: Get content property for blog post by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the blog post.
      - Parameters:
        - Blogpostid (int) from Route
          - Description: The ID of the blog post for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the property being requested

      - Returns: ActionResult<ContentProperty>
    - Put /blogposts/{blogpost-id}/properties/{property-id}
      - Description: Update content property for blog post by id
      - Summary: Update a content property for blog post by its id. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to edit the blog post.
      - Parameters:
        - Blogpostid (int) from Route
          - Description: The ID of the blog post the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /blogposts/{blogpost-id}/properties/{property-id}
      - Description: Delete content property for blogpost by id
      - Summary: Deletes a content property for a blogpost by its id. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to edit the blog post.
      - Parameters:
        - Blogpostid (int) from Route
          - Description: The ID of the blog post the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Operation
    - Get /blogposts/{id}/operations
      - Description: Get permitted operations for blog post
      - Summary: Returns the permitted operations on specific blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the parent content of the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Version
    - Get /blogposts/{id}/versions
      - Description: Get blog post versions
      - Summary: Returns the versions of specific blog post. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post to be queried for its versions. If you don't know the blog post ID, use Get blog posts and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of versions per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult
    - Get /blogposts/{blogpost-id}/versions/{version-number}
      - Description: Get version details for blog post version
      - Summary: Retrieves version details for the specified blog post and version number.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the blog post.
      - Parameters:
        - Blogpostid (int) from Route
          - Description: The ID of the blog post for which version details should be returned.

        - Versionnumber (int) from Route
          - Description: The version number of the blog post to be returned.

      - Returns: ActionResult<DetailedVersion>

- Content
    - Post /content/convert-ids-to-types
      - Description: Convert content ids to content types
      - Summary: Converts a list of content ids into their associated content types. This is useful for users migrating from v1 to v2
who may have stored just content ids without their associated type. This will return types as they should be used in v2.
Notably, this will return `inline-comment` for inline comments and `footer-comment` for footer comments, which is distinct from them
both being represented by `comment` in v1.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the requested content. Any content that the user does not have permission to view or does not exist will map to `null` in the response.
      - Parameters:
        - ContentIds (IArray) from Body

      - Returns: ActionResult<ContentIdToContentTypeResponse>

- Custom Content
    - Get /custom-content
      - Description: Get custom content by type
      - Summary: Returns all custom content for a given type. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the custom content, the container of the custom content, and the corresponding space (if different from the container).
      - Parameters:
        - Type (string) from Query
          - Description: The type of custom content being requested. See: https://developer.atlassian.com/cloud/confluence/custom-content/ for additional details on custom content.

        - Id (Id[]) from Query
          - Description: Filter the results based on custom content ids. Multiple custom content ids can be specified as a comma-separated list.

        - Spaceid (Spaceid[]) from Query
          - Description: Filter the results based on space ids. Multiple space ids can be specified as a comma-separated list.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

Note: If the custom content body type is `storage`, the `storage` and `atlas_doc_format` body formats are able to be returned. If the custom content body type is `raw`, only the `raw` body format is able to be returned.

      - Returns: ActionResult
    - Post /custom-content
      - Description: Create custom content
      - Summary: Creates a new custom content in the given space, page, blogpost or other custom content.

Only one of `spaceId`, `pageId`, `blogPostId`, or `customContentId` is required in the request body.
      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page or blogpost and its corresponding space. Permission to create custom content in the space.
      - Parameters:
      - Returns: ActionResult
    - Get /custom-content/{id}
      - Description: Get custom content by id
      - Summary: Returns a specific piece of custom content. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the custom content, the container of the custom content, and the corresponding space (if different from the container).
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the custom content to be returned. If you don't know the custom content ID, use Get Custom Content by Type and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

Note: If the custom content body type is `storage`, the `storage` and `atlas_doc_format` body formats are able to be returned. If the custom content body type is `raw`, only the `raw` body format is able to be returned.

        - Version (int) from Query
          - Description: Allows you to retrieve a previously published version. Specify the previous version's number to retrieve its details.

        - Includelabels (boolean) from Query
          - Description: Includes labels associated with this custom content in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeproperties (boolean) from Query
          - Description: Includes content properties associated with this custom content in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeoperations (boolean) from Query
          - Description: Includes operations associated with this custom content in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversions (boolean) from Query
          - Description: Includes versions associated with this custom content in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversion (boolean) from Query
          - Description: Includes the current version associated with this custom content in the response.
By default this is included and can be omitted by setting the value to `false`.

      - Returns: ActionResult
    - Put /custom-content/{id}
      - Description: Update custom content
      - Summary: Update a custom content by id.

`spaceId` is always required and maximum one of `pageId`, `blogPostId`, or `customContentId` is allowed in the request body.
      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page or blogpost and its corresponding space. Permission to update custom content in the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the custom content to be updated. If you don't know the custom content ID, use Get Custom Content by Type and filter the results.

      - Returns: ActionResult
    - Delete /custom-content/{id}
      - Description: Delete custom content
      - Summary: Delete a custom content by id.

Deleting a custom content will either move it to the trash or permanently delete it (purge it), depending on the apiSupport.
To permanently delete a **trashed** custom content, the endpoint must be called with the following param `purge=true`.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page or blogpost and its corresponding space.
Permission to delete custom content in the space.
Permission to administer the space (if attempting to purge).
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the custom content to be deleted.

        - Purge (boolean) from Query
          - Description: If attempting to purge the custom content.

      - Returns: ActionResult

- Attachment
    - Get /custom-content/{id}/attachments
      - Description: Get attachments for custom content
      - Summary: Returns the attachments of specific custom content. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the custom content and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the custom content for which attachments should be returned.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Status (Status[]) from Query
          - Description: Filter the results to attachments based on their status. By default, `current` and `archived` are used.

        - MediaType (string) from Query
          - Description: Filters on the mediaType of attachments. Only one may be specified.

        - Filename (string) from Query
          - Description: Filters on the file-name of attachments. Only one may be specified.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Comment
    - Get /custom-content/{id}/footer-comments
      - Description: Get custom content comments
      - Summary: Returns the comments of the specific custom content.
The number of results is limited by the `limit` parameter and additional results (if available) will be available through
the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the custom content and its corresponding containers.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the custom content for which comments should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult

- Label
    - Get /custom-content/{id}/labels
      - Description: Get labels for custom content
      - Summary: Returns the labels for a specific piece of custom content. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the custom content and its corresponding space.
Only labels that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the custom content for which labels should be returned.

        - Prefix (string) from Query
          - Description: Filter the results to labels based on their prefix.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Operation
    - Get /custom-content/{id}/operations
      - Description: Get permitted operations for custom content
      - Summary: Returns the permitted operations on specific custom content.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the parent content of the custom content and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the custom content for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Content Properties
    - Get /custom-content/{custom-content-id}/properties
      - Description: Get content properties for custom content
      - Summary: Retrieves Content Properties tied to a specified custom content.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the custom content.
      - Parameters:
        - Customcontentid (int) from Route
          - Description: The ID of the custom content for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /custom-content/{custom-content-id}/properties
      - Description: Create content property for custom content
      - Summary: Creates a new content property for a piece of custom content.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to update the custom content.
      - Parameters:
        - Customcontentid (int) from Route
          - Description: The ID of the custom content to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /custom-content/{custom-content-id}/properties/{property-id}
      - Description: Get content property for custom content by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified custom content.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the page.
      - Parameters:
        - Customcontentid (int) from Route
          - Description: The ID of the custom content for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the content property being requested.

      - Returns: ActionResult<ContentProperty>
    - Put /custom-content/{custom-content-id}/properties/{property-id}
      - Description: Update content property for custom content by id
      - Summary: Update a content property for a piece of custom content by its id. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to edit the custom content.
      - Parameters:
        - Customcontentid (int) from Route
          - Description: The ID of the custom content the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /custom-content/{custom-content-id}/properties/{property-id}
      - Description: Delete content property for custom content by id
      - Summary: Deletes a content property for a piece of custom content by its id. 

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to edit the custom content.
      - Parameters:
        - Customcontentid (int) from Route
          - Description: The ID of the custom content the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Label
    - Get /labels
      - Description: Get labels
      - Summary: Returns all labels. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to access the Confluence site ('Can use' global permission).
Only labels that the user has permission to view will be returned.
      - Parameters:
        - Labelid (Labelid[]) from Query
          - Description: Filters on label ID. Multiple IDs can be specified as a comma-separated list.

        - Prefix (Prefix[]) from Query
          - Description: Filters on label prefix. Multiple IDs can be specified as a comma-separated list.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Limit (int) from Query
          - Description: Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Attachment
    - Get /labels/{id}/attachments
      - Description: Get attachments for label
      - Summary: Returns the attachments of specified label. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the attachment and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the label for which attachments should be returned.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Blog Post
    - Get /labels/{id}/blogposts
      - Description: Get blog posts for label
      - Summary: Returns the blogposts of specified label. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the label for which blog posts should be returned.

        - Spaceid (Spaceid[]) from Query
          - Description: Filter the results based on space ids. Multiple space ids can be specified as a comma-separated list.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of blog posts per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Page
    - Get /labels/{id}/pages
      - Description: Get pages for label
      - Summary: Returns the pages of specified label. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the label for which pages should be returned.

        - Spaceid (Spaceid[]) from Query
          - Description: Filter the results based on space ids. Multiple space ids can be specified as a comma-separated list.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /pages
      - Description: Get pages
      - Summary: Returns all pages. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to access the Confluence site ('Can use' global permission).
Only pages that the user has permission to view will be returned.
      - Parameters:
        - Id (Id[]) from Query
          - Description: Filter the results based on page ids. Multiple page ids can be specified as a comma-separated list.

        - Spaceid (Spaceid[]) from Query
          - Description: Filter the results based on space ids. Multiple space ids can be specified as a comma-separated list.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Status (Status[]) from Query
          - Description: Filter the results to pages based on their status. By default, `current` and `archived` are used.

        - Title (string) from Query
          - Description: Filter the results to pages based on their title.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /pages
      - Description: Create page
      - Summary: Creates a page in the space.

Pages are created as published by default unless specified as a draft in the status field. If creating a published page, the title must be specified.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the corresponding space. Permission to create a page in the space.
      - Parameters:
        - Embedded (boolean) from Query
          - Description: Tag the content as embedded and content will be created in NCS.

        - Private (boolean) from Query
          - Description: The page will be private. Only the user who creates this page will have permission to view and edit one.

        - Rootlevel (boolean) from Query
          - Description: The page will be created at the root level of the space (outside the space homepage tree). If true, then a 
value may not be supplied for the `parentId` body parameter.

      - Returns: ActionResult
    - Get /pages/{id}
      - Description: Get page by id
      - Summary: Returns a specific page.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page to be returned. If you don't know the page ID, use Get pages and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Getdraft (boolean) from Query
          - Description: Retrieve the draft version of this page.

        - Status (Status[]) from Query
          - Description: Filter the page being retrieved by its status.

        - Version (int) from Query
          - Description: Allows you to retrieve a previously published version. Specify the previous version's number to retrieve its details.

        - Includelabels (boolean) from Query
          - Description: Includes labels associated with this page in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeproperties (boolean) from Query
          - Description: Includes content properties associated with this page in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeoperations (boolean) from Query
          - Description: Includes operations associated with this page in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includelikes (boolean) from Query
          - Description: Includes likes associated with this page in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversions (boolean) from Query
          - Description: Includes versions associated with this page in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversion (boolean) from Query
          - Description: Includes the current version associated with this page in the response.
By default this is included and can be omitted by setting the value to `false`.

        - Includefavoritedbycurrentuserstatus (boolean) from Query
          - Description: Includes whether this page has been favorited by the current user.

      - Returns: ActionResult
    - Put /pages/{id}
      - Description: Update page
      - Summary: Update a page by id.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the page and its corresponding space. Permission to update pages in the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page to be updated. If you don't know the page ID, use Get Pages and filter the results.

      - Returns: ActionResult
    - Delete /pages/{id}
      - Description: Delete page
      - Summary: Delete a page by id.

By default this will delete pages that are non-drafts. To delete a page that is a draft, the endpoint must be called on a 
draft with the following param `draft=true`. Discarded drafts are not sent to the trash and are permanently deleted.

Deleting a page moves the page to the trash, where it can be restored later. To permanently delete a page (or "purge" it),
the endpoint must be called on a **trashed** page with the following param `purge=true`.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the page and its corresponding space.
Permission to delete pages in the space.
Permission to administer the space (if attempting to purge).
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page to be deleted.

        - Purge (boolean) from Query
          - Description: If attempting to purge the page.

        - Draft (boolean) from Query
          - Description: If attempting to delete a page that is a draft.

      - Returns: ActionResult

- Attachment
    - Get /pages/{id}/attachments
      - Description: Get attachments for page
      - Summary: Returns the attachments of specific page. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which attachments should be returned.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Status (Status[]) from Query
          - Description: Filter the results to attachments based on their status. By default, `current` and `archived` are used.

        - MediaType (string) from Query
          - Description: Filters on the mediaType of attachments. Only one may be specified.

        - Filename (string) from Query
          - Description: Filters on the file-name of attachments. Only one may be specified.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Custom Content
    - Get /pages/{id}/custom-content
      - Description: Get custom content by type in page
      - Summary: Returns all custom content for a given type within a given page. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the custom content, the container of the custom content (page), and the corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which custom content should be returned.

        - Type (string) from Query
          - Description: The type of custom content being requested. See: https://developer.atlassian.com/cloud/confluence/custom-content/ for additional details on custom content.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

Note: If the custom content body type is `storage`, the `storage` and `atlas_doc_format` body formats are able to be returned. If the custom content body type is `raw`, only the `raw` body format is able to be returned.

      - Returns: ActionResult

- Label
    - Get /pages/{id}/labels
      - Description: Get labels for page
      - Summary: Returns the labels of specific page. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page and its corresponding space.
Only labels that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which labels should be returned.

        - Prefix (string) from Query
          - Description: Filter the results to labels based on their prefix.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Like
    - Get /pages/{id}/likes/count
      - Description: Get like count for page
      - Summary: Returns the count of likes of specific page.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which like count should be returned.

      - Returns: ActionResult
    - Get /pages/{id}/likes/users
      - Description: Get account IDs of likes for page
      - Summary: Returns the account IDs of likes of specific page.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which like count should be returned.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of account IDs per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Operation
    - Get /pages/{id}/operations
      - Description: Get permitted operations for page
      - Summary: Returns the permitted operations on specific page.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to view the parent content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Content Properties
    - Get /pages/{page-id}/properties
      - Description: Get content properties for page
      - Summary: Retrieves Content Properties tied to a specified page.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the page.
      - Parameters:
        - Pageid (int) from Route
          - Description: The ID of the page for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /pages/{page-id}/properties
      - Description: Create content property for page
      - Summary: Creates a new content property for a page.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to update the page.
      - Parameters:
        - Pageid (int) from Route
          - Description: The ID of the page to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /pages/{page-id}/properties/{property-id}
      - Description: Get content property for page by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified page.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the page.
      - Parameters:
        - Pageid (int) from Route
          - Description: The ID of the page for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the content property being requested.

      - Returns: ActionResult<ContentProperty>
    - Put /pages/{page-id}/properties/{property-id}
      - Description: Update content property for page by id
      - Summary: Update a content property for a page by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the page.
      - Parameters:
        - Pageid (int) from Route
          - Description: The ID of the page the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /pages/{page-id}/properties/{property-id}
      - Description: Delete content property for page by id
      - Summary: Deletes a content property for a page by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the page.
      - Parameters:
        - Pageid (int) from Route
          - Description: The ID of the page the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Version
    - Get /pages/{id}/versions
      - Description: Get page versions
      - Summary: Returns the versions of specific page.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page to be queried for its versions. If you don't know the page ID, use Get pages and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of versions per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult

- Whiteboard
    - Post /whiteboards
      - Description: Create whiteboard
      - Summary: Creates a whiteboard in the space.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the corresponding space. Permission to create a whiteboard in the space.
      - Parameters:
        - Private (boolean) from Query
          - Description: The whiteboard will be private. Only the user who creates this whiteboard will have permission to view and edit one.

        - SpaceId (string) from Body

        - Title (string) from Body

        - ParentId (string) from Body

      - Returns: ActionResult
    - Get /whiteboards/{id}
      - Description: Get whiteboard by id
      - Summary: Returns a specific whiteboard.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the whiteboard and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard to be returned

      - Returns: ActionResult
    - Delete /whiteboards/{id}
      - Description: Delete whiteboard
      - Summary: Delete a whiteboard by id.

Deleting a whiteboard moves the whiteboard to the trash, where it can be restored later

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the whiteboard and its corresponding space.
Permission to delete whiteboards in the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard to be deleted.

      - Returns: ActionResult

- Content Properties
    - Get /whiteboards/{id}/properties
      - Description: Get content properties for whiteboard
      - Summary: Retrieves Content Properties tied to a specified whiteboard.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the whiteboard.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /whiteboards/{id}/properties
      - Description: Create content property for whiteboard
      - Summary: Creates a new content property for a whiteboard.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to update the whiteboard.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /whiteboards/{whiteboard-id}/properties/{property-id}
      - Description: Get content property for whiteboard by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified whiteboard.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the whiteboard.
      - Parameters:
        - Whiteboardid (int) from Route
          - Description: The ID of the whiteboard for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the content property being requested.

      - Returns: ActionResult<ContentProperty>
    - Put /whiteboards/{whiteboard-id}/properties/{property-id}
      - Description: Update content property for whiteboard by id
      - Summary: Update a content property for a whiteboard by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the whiteboard.
      - Parameters:
        - Whiteboardid (int) from Route
          - Description: The ID of the whiteboard the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /whiteboards/{whiteboard-id}/properties/{property-id}
      - Description: Delete content property for whiteboard by id
      - Summary: Deletes a content property for a whiteboard by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the whiteboard.
      - Parameters:
        - Whiteboardid (int) from Route
          - Description: The ID of the whiteboard the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Operation
    - Get /whiteboards/{id}/operations
      - Description: Get permitted operations for a whiteboard
      - Summary: Returns the permitted operations on specific whiteboard.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the whiteboard and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Ancestors
    - Get /whiteboards/{id}/ancestors
      - Description: Get all ancestors of whiteboard
      - Summary: Returns all ancestors for a given whiteboard by ID in top-to-bottom order (that is, the highest ancestor is the first
item in the response payload). The number of results is limited by the `limit` parameter and additional results (if available)
will be available by calling this endpoint with the ID of first ancestor in the response payload.

This endpoint returns minimal information about each ancestor. To fetch more details, use a related endpoint, such
as [Get whiteboard by id](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-whiteboard/#api-whiteboards-id-get).

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission).
Permission to view the whiteboard and its corresponding space
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard.

        - Limit (int) from Query
          - Description: Maximum number of items per result to return. If more results exist, call the endpoint with the highest ancestor's ID to fetch the next set of results.

      - Returns: ActionResult

- Database
    - Post /databases
      - Description: Create database
      - Summary: Creates a database in the space.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the corresponding space. Permission to create a database in the space.
      - Parameters:
        - Private (boolean) from Query
          - Description: The database will be private. Only the user who creates this database will have permission to view and edit one.

        - SpaceId (string) from Body

        - Title (string) from Body

        - ParentId (string) from Body

      - Returns: ActionResult
    - Get /databases/{id}
      - Description: Get database by id
      - Summary: Returns a specific database.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the database and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the database to be returned

      - Returns: ActionResult
    - Delete /databases/{id}
      - Description: Delete database
      - Summary: Delete a database by id.

Deleting a database moves the database to the trash, where it can be restored later

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the database and its corresponding space.
Permission to delete databases in the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the database to be deleted.

      - Returns: ActionResult

- Content Properties
    - Get /databases/{id}/properties
      - Description: Get content properties for database
      - Summary: Retrieves Content Properties tied to a specified database.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the database.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the database for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /databases/{id}/properties
      - Description: Create content property for database
      - Summary: Creates a new content property for a database.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to update the database.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the database to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /databases/{database-id}/properties/{property-id}
      - Description: Get content property for database by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified database.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the database.
      - Parameters:
        - Databaseid (int) from Route
          - Description: The ID of the database for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the content property being requested.

      - Returns: ActionResult<ContentProperty>
    - Put /databases/{database-id}/properties/{property-id}
      - Description: Update content property for database by id
      - Summary: Update a content property for a database by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the database.
      - Parameters:
        - Databaseid (int) from Route
          - Description: The ID of the database the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /databases/{database-id}/properties/{property-id}
      - Description: Delete content property for database by id
      - Summary: Deletes a content property for a database by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the database.
      - Parameters:
        - Databaseid (int) from Route
          - Description: The ID of the database the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Operation
    - Get /databases/{id}/operations
      - Description: Get permitted operations for a database
      - Summary: Returns the permitted operations on specific database.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the database and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the database for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Ancestors
    - Get /databases/{id}/ancestors
      - Description: Get all ancestors of database
      - Summary: Returns all ancestors for a given database by ID in top-to-bottom order (that is, the highest ancestor is the first
item in the response payload). The number of results is limited by the `limit` parameter and additional results (if available)
will be available by calling this endpoint with the ID of first ancestor in the response payload.

This endpoint returns minimal information about each ancestor. To fetch more details, use a related endpoint, such
as [Get database by id](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-database/#api-databases-id-get).

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission).
Permission to view the database and its corresponding space
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the database.

        - Limit (int) from Query
          - Description: Maximum number of items per result to return. If more results exist, call the endpoint with the highest ancestor's ID to fetch the next set of results.

      - Returns: ActionResult

- Smart Link
    - Post /embeds
      - Description: Create Smart Link in the content tree
      - Summary: Creates a Smart Link in the content tree in the space.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the corresponding space. Permission to create a Smart Link in the content tree in the space.
      - Parameters:
        - SpaceId (string) from Body

        - Title (string) from Body

        - ParentId (string) from Body

        - EmbedUrl (string) from Body

      - Returns: ActionResult
    - Get /embeds/{id}
      - Description: Get Smart Link in the content tree by id
      - Summary: Returns a specific Smart Link in the content tree.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the Smart Link in the content tree and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the Smart Link in the content tree to be returned.

      - Returns: ActionResult
    - Delete /embeds/{id}
      - Description: Delete Smart Link in the content tree
      - Summary: Delete a Smart Link in the content tree by id.

Deleting a Smart Link in the content tree moves the Smart Link to the trash, where it can be restored later

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the Smart Link in the content tree and its corresponding space.
Permission to delete Smart Links in the content tree in the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the Smart Link in the content tree to be deleted.

      - Returns: ActionResult

- Content Properties
    - Get /embeds/{id}/properties
      - Description: Get content properties for Smart Link in the content tree
      - Summary: Retrieves Content Properties tied to a specified Smart Link in the content tree.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the Smart Link in the content tree.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the Smart Link in the content tree for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /embeds/{id}/properties
      - Description: Create content property for Smart Link in the content tree
      - Summary: Creates a new content property for a Smart Link in the content tree.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to update the Smart Link in the content tree.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the Smart Link in the content tree to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /embeds/{embed-id}/properties/{property-id}
      - Description: Get content property for Smart Link in the content tree by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified Smart Link in the content tree.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the Smart Link in the content tree.
      - Parameters:
        - Embedid (int) from Route
          - Description: The ID of the Smart Link in the content tree for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the content property being requested.

      - Returns: ActionResult<ContentProperty>
    - Put /embeds/{embed-id}/properties/{property-id}
      - Description: Update content property for Smart Link in the content tree by id
      - Summary: Update a content property for a Smart Link in the content tree by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the Smart Link in the content tree.
      - Parameters:
        - Embedid (int) from Route
          - Description: The ID of the Smart Link in the content tree the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /embeds/{embed-id}/properties/{property-id}
      - Description: Delete content property for Smart Link in the content tree by id
      - Summary: Deletes a content property for a Smart Link in the content tree by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the Smart Link in the content tree.
      - Parameters:
        - Embedid (int) from Route
          - Description: The ID of the Smart Link in the content tree the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Operation
    - Get /embeds/{id}/operations
      - Description: Get permitted operations for a Smart Link in the content tree
      - Summary: Returns the permitted operations on specific Smart Link in the content tree.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the Smart Link in the content tree and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the Smart Link in the content tree for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Ancestors
    - Get /embeds/{id}/ancestors
      - Description: Get all ancestors of Smart Link in content tree
      - Summary: Returns all ancestors for a given Smart Link in the content tree by ID in top-to-bottom order (that is, the highest ancestor is
the first item in the response payload). The number of results is limited by the `limit` parameter and additional results 
(if available) will be available by calling this endpoint with the ID of first ancestor in the response payload.

This endpoint returns minimal information about each ancestor. To fetch more details, use a related endpoint, such
as [Get Smart Link in the content tree by id](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-smart-link/#api-embeds-id-get).

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission).
Permission to view the Smart Link in the content tree and its corresponding space
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the Smart Link in the content tree.

        - Limit (int) from Query
          - Description: Maximum number of items per result to return. If more results exist, call the endpoint with the highest ancestor's ID to fetch the next set of results.

      - Returns: ActionResult

- Version
    - Get /pages/{page-id}/versions/{version-number}
      - Description: Get version details for page version
      - Summary: Retrieves version details for the specified page and version number.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the page.
      - Parameters:
        - Pageid (int) from Route
          - Description: The ID of the page for which version details should be returned.

        - Versionnumber (int) from Route
          - Description: The version number of the page to be returned.

      - Returns: ActionResult<DetailedVersion>
    - Get /custom-content/{custom-content-id}/versions
      - Description: Get custom content versions
      - Summary: Returns the versions of specific custom content.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the custom content and its corresponding page and space.
      - Parameters:
        - Customcontentid (int) from Route
          - Description: The ID of the custom content to be queried for its versions. If you don't know the custom content ID, use Get custom-content by type and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

Note: If the custom content body type is `storage`, the `storage` and `atlas_doc_format` body formats are able to be returned. If the custom content body type is `raw`, only the `raw` body format is able to be returned.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of versions per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult
    - Get /custom-content/{custom-content-id}/versions/{version-number}
      - Description: Get version details for custom content version
      - Summary: Retrieves version details for the specified custom content and version number.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the page.
      - Parameters:
        - Customcontentid (int) from Route
          - Description: The ID of the custom content for which version details should be returned.

        - Versionnumber (int) from Route
          - Description: The version number of the custom content to be returned.

      - Returns: ActionResult<DetailedVersion>

- Space
    - Get /spaces
      - Description: Get spaces
      - Summary: Returns all spaces. The results will be sorted by id ascending. The number of results is limited by the `limit` parameter and
additional results (if available) will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission).
Only spaces that the user has permission to view will be returned.
      - Parameters:
        - Ids (Ids[]) from Query
          - Description: Filter the results to spaces based on their IDs. Multiple IDs can be specified as a comma-separated list.

        - Keys (Keys[]) from Query
          - Description: Filter the results to spaces based on their keys. Multiple keys can be specified as a comma-separated list.

        - Type (string) from Query
          - Description: Filter the results to spaces based on their type.

        - Status (string) from Query
          - Description: Filter the results to spaces based on their status.

        - Labels (Labels[]) from Query
          - Description: Filter the results to spaces based on their labels. Multiple labels can be specified as a comma-separated list.

        - Favoritedby (string) from Query
          - Description: Filter the results to spaces favorited by the user with the specified account ID.

        - Notfavoritedby (string) from Query
          - Description: Filter the results to spaces NOT favorited by the user with the specified account ID.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Descriptionformat (string) from Query
          - Description: The content format type to be returned in the `description` field of the response. If available, the representation will be available under a response field of the same name under the `description` field.

        - Includeicon (boolean) from Query
          - Description: If the icon for the space should be fetched or not.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of spaces per result to return. If more results exist, use the `Link` response header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /spaces/{id}
      - Description: Get space by id
      - Summary: Returns a specific space.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space to be returned.

        - Descriptionformat (string) from Query
          - Description: The content format type to be returned in the `description` field of the response. If available, the representation will be available under a response field of the same name under the `description` field.

        - Includeicon (boolean) from Query
          - Description: If the icon for the space should be fetched or not.

        - Includeoperations (boolean) from Query
          - Description: Includes operations associated with this space in the response.
The number of results will be limited to 50 and sorted in the default sort order.
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeproperties (boolean) from Query
          - Description: Includes space properties associated with this space in the response.
The number of results will be limited to 50 and sorted in the default sort order.
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includepermissions (boolean) from Query
          - Description: Includes space permissions associated with this space in the response.
The number of results will be limited to 50 and sorted in the default sort order.
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includelabels (boolean) from Query
          - Description: Includes labels associated with this space in the response.
The number of results will be limited to 50 and sorted in the default sort order.
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

      - Returns: ActionResult

- Blog Post
    - Get /spaces/{id}/blogposts
      - Description: Get blog posts in space
      - Summary: Returns all blog posts in a space. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission) and view the space.
Only blog posts that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which blog posts should be returned.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Status (Status[]) from Query
          - Description: Filter the results to blog posts based on their status. By default, `current` is used.

        - Title (string) from Query
          - Description: Filter the results to blog posts based on their title.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of blog posts per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Label
    - Get /spaces/{id}/labels
      - Description: Get labels for space
      - Summary: Returns the labels of specific space. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the space.
Only labels that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which labels should be returned.

        - Prefix (string) from Query
          - Description: Filter the results to labels based on their prefix.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /spaces/{id}/content/labels
      - Description: Get labels for space content
      - Summary: Returns the labels of space content (pages, blogposts etc). The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the space.
Only labels that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which labels should be returned.

        - Prefix (string) from Query
          - Description: Filter the results to labels based on their prefix.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of labels per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Custom Content
    - Get /spaces/{id}/custom-content
      - Description: Get custom content by type in space
      - Summary: Returns all custom content for a given type within a given space. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the custom content and the corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which custom content should be returned.

        - Type (string) from Query
          - Description: The type of custom content being requested. See: https://developer.atlassian.com/cloud/confluence/custom-content/ for additional details on custom content.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

Note: If the custom content body type is `storage`, the `storage` and `atlas_doc_format` body formats are able to be returned. If the custom content body type is `raw`, only the `raw` body format is able to be returned.

      - Returns: ActionResult

- Operation
    - Get /spaces/{id}/operations
      - Description: Get permitted operations for space
      - Summary: Returns the permitted operations on specific space.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Page
    - Get /spaces/{id}/pages
      - Description: Get pages in space
      - Summary: Returns all pages in a space. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission) and 'View' permission for the space.
Only pages that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which pages should be returned.

        - Depth (string) from Query
          - Description: Filter the results to pages at the root level of the space or to all pages in the space.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Status (Status[]) from Query
          - Description: Filter the results to pages based on their status. By default, `current` and `archived` are used.

        - Title (string) from Query
          - Description: Filter the results to pages based on their title.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Space Properties
    - Get /spaces/{space-id}/properties
      - Description: Get space properties in space
      - Summary: Returns all properties for the given space. Space properties are a key-value storage associated with a space.
The limit parameter specifies the maximum number of results returned in a single response. Use the `link` response header
to paginate through additional results.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission) and 'View' permission for the space.
      - Parameters:
        - Spaceid (int) from Route
          - Description: The ID of the space for which space properties should be returned.

        - Key (string) from Query
          - Description: The key of the space property to retrieve. This should be used when a user knows the key of their property, but needs to retrieve the id for use in other methods.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /spaces/{space-id}/properties
      - Description: Create space property in space
      - Summary: Creates a new space property.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission) and 'Admin' permission for the space.
      - Parameters:
        - Spaceid (int) from Route
          - Description: The ID of the space for which space properties should be returned.

        - SpacePropertyCreateRequest (ISpacePropertyCreateRequest) from Body

      - Returns: ActionResult
    - Get /spaces/{space-id}/properties/{property-id}
      - Description: Get space property by id
      - Summary: Retrieve a space property by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission) and 'View' permission for the space.
      - Parameters:
        - Spaceid (int) from Route
          - Description: The ID of the space the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be retrieved.

      - Returns: ActionResult<SpaceProperty>
    - Put /spaces/{space-id}/properties/{property-id}
      - Description: Update space property by id
      - Summary: Update a space property by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission) and 'Admin' permission for the space.
      - Parameters:
        - Spaceid (int) from Route
          - Description: The ID of the space the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - SpacePropertyUpdateRequest (ISpacePropertyUpdateRequest) from Body

      - Returns: ActionResult<SpaceProperty>
    - Delete /spaces/{space-id}/properties/{property-id}
      - Description: Delete space property by id
      - Summary: Deletes a space property by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission) and 'Admin' permission for the space.
      - Parameters:
        - Spaceid (int) from Route
          - Description: The ID of the space the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Space Permissions
    - Get /spaces/{id}/permissions
      - Description: Get space permissions
      - Summary: Returns space permissions for a specific space.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space to be returned.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of spaces per result to return. If more results exist, use the `Link` response header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Comment
    - Get /pages/{id}/footer-comments
      - Description: Get footer comments for page
      - Summary: Returns the root footer comments of specific page. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which footer comments should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Status (Status[]) from Query
          - Description: Filter the footer comment being retrieved by its status.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of footer comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /pages/{id}/inline-comments
      - Description: Get inline comments for page
      - Summary: Returns the root inline comments of specific page. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which inline comments should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Status (Status[]) from Query
          - Description: Filter the inline comment being retrieved by its status.

        - Resolutionstatus (Resolutionstatus[]) from Query
          - Description: Filter the inline comment being retrieved by its resolution status.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of inline comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /blogposts/{id}/footer-comments
      - Description: Get footer comments for blog post
      - Summary: Returns the root footer comments of specific blog post. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which footer comments should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Status (Status[]) from Query
          - Description: Filter the footer comment being retrieved by its status.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of footer comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /blogposts/{id}/inline-comments
      - Description: Get inline comments for blog post
      - Summary: Returns the root inline comments of specific blog post. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which inline comments should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Status (Status[]) from Query
          - Description: Filter the inline comment being retrieved by its status.

        - Resolutionstatus (Resolutionstatus[]) from Query
          - Description: Filter the inline comment being retrieved by its resolution status.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of inline comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /footer-comments
      - Description: Get footer comments
      - Summary: Returns all footer comments. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the container and its corresponding space.
      - Parameters:
        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of footer comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /footer-comments
      - Description: Create footer comment
      - Summary: Create a footer comment.

The footer comment can be made against several locations: 
- at the top level (specifying pageId or blogPostId in the request body)
- as a reply (specifying parentCommentId in the request body)
- against an attachment (note: this is different than the comments added via the attachment properties page on the UI, which are referred to as version comments)
- against a custom content

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blogpost and its corresponding space. Permission to create comments in the space.
      - Parameters:
        - CreateFooterCommentModel (ICreateFooterCommentModel) from Body

      - Returns: ActionResult
    - Get /footer-comments/{comment-id}
      - Description: Get footer comment by id
      - Summary: Retrieves a footer comment by id

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the container and its corresponding space.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment to be retrieved.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Version (int) from Query
          - Description: Allows you to retrieve a previously published version. Specify the previous version's number to retrieve its details.

        - Includeproperties (boolean) from Query
          - Description: Includes content properties associated with this footer comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeoperations (boolean) from Query
          - Description: Includes operations associated with this footer comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includelikes (boolean) from Query
          - Description: Includes likes associated with this footer comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversions (boolean) from Query
          - Description: Includes versions associated with this footer comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversion (boolean) from Query
          - Description: Includes the current version associated with this footer comment in the response.
By default this is included and can be omitted by setting the value to `false`.

      - Returns: ActionResult
    - Put /footer-comments/{comment-id}
      - Description: Update footer comment
      - Summary: Update a footer comment. This can be used to update the body text of a comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blogpost and its corresponding space. Permission to create comments in the space.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment to be retrieved.

      - Returns: ActionResult<FooterCommentModel>
    - Delete /footer-comments/{comment-id}
      - Description: Delete footer comment
      - Summary: Deletes a footer comment. This is a permanent deletion and cannot be reverted.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blogpost and its corresponding space. Permission to delete comments in the space.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment to be retrieved.

      - Returns: ActionResult
    - Get /footer-comments/{id}/children
      - Description: Get children footer comments
      - Summary: Returns the children footer comments of specific comment. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the parent comment for which footer comment children should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of footer comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Like
    - Get /footer-comments/{id}/likes/count
      - Description: Get like count for footer comment
      - Summary: Returns the count of likes of specific footer comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page/blogpost and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the footer comment for which like count should be returned.

      - Returns: ActionResult
    - Get /footer-comments/{id}/likes/users
      - Description: Get account IDs of likes for footer comment
      - Summary: Returns the account IDs of likes of specific footer comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page/blogpost and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the footer comment for which like count should be returned.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of account IDs per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Operation
    - Get /footer-comments/{id}/operations
      - Description: Get permitted operations for footer comment
      - Summary: Returns the permitted operations on specific footer comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the parent content of the footer comment and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the footer comment for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Version
    - Get /footer-comments/{id}/versions
      - Description: Get footer comment versions
      - Summary: Retrieves the versions of the specified footer comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the footer comment for which versions should be returned

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of versions per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult
    - Get /footer-comments/{id}/versions/{version-number}
      - Description: Get version details for footer comment version
      - Summary: Retrieves version details for the specified footer comment version.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the footer comment for which version details should be returned.

        - Versionnumber (int) from Route
          - Description: The version number of the footer comment to be returned.

      - Returns: ActionResult<DetailedVersion>

- Comment
    - Get /inline-comments
      - Description: Get inline comments
      - Summary: Returns all inline comments. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of footer comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /inline-comments
      - Description: Create inline comment
      - Summary: Create an inline comment. This can be at the top level (specifying pageId or blogPostId in the request body)
or as a reply (specifying parentCommentId in the request body). Note the inlineCommentProperties object in the
request body is used to select the text the inline comment should be tied to. This is what determines the text 
highlighting when viewing a page in Confluence.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blogpost and its corresponding space. Permission to create comments in the space.
      - Parameters:
        - CreateInlineCommentModel (ICreateInlineCommentModel) from Body

      - Returns: ActionResult
    - Get /inline-comments/{comment-id}
      - Description: Get inline comment by id
      - Summary: Retrieves an inline comment by id

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blogpost and its corresponding space.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment to be retrieved.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Version (int) from Query
          - Description: Allows you to retrieve a previously published version. Specify the previous version's number to retrieve its details.

        - Includeproperties (boolean) from Query
          - Description: Includes content properties associated with this inline comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeoperations (boolean) from Query
          - Description: Includes operations associated with this inline comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includelikes (boolean) from Query
          - Description: Includes likes associated with this inline comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversions (boolean) from Query
          - Description: Includes versions associated with this inline comment in the response.
The number of results will be limited to 50 and sorted in the default sort order. 
A `meta` and `_links` property will be present to indicate if more results are available and a link to retrieve the rest of the results.

        - Includeversion (boolean) from Query
          - Description: Includes the current version associated with this inline comment in the response.
By default this is included and can be omitted by setting the value to `false`.

      - Returns: ActionResult
    - Put /inline-comments/{comment-id}
      - Description: Update inline comment
      - Summary: Update an inline comment. This can be used to update the body text of a comment and/or to resolve the comment

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blogpost and its corresponding space. Permission to create comments in the space.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment to be retrieved.

        - UpdateInlineCommentModel (IUpdateInlineCommentModel) from Body

      - Returns: ActionResult
    - Delete /inline-comments/{comment-id}
      - Description: Delete inline comment
      - Summary: Deletes an inline comment. This is a permanent deletion and cannot be reverted.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blogpost and its corresponding space. Permission to delete comments in the space.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment to be deleted.

      - Returns: ActionResult
    - Get /inline-comments/{id}/children
      - Description: Get children inline comments
      - Summary: Returns the children inline comments of specific comment. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the parent comment for which inline comment children should be returned.

        - Bodyformat (string) from Query
          - Description: The content format type to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of footer comments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Like
    - Get /inline-comments/{id}/likes/count
      - Description: Get like count for inline comment
      - Summary: Returns the count of likes of specific inline comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page/blogpost and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the inline comment for which like count should be returned.

      - Returns: ActionResult
    - Get /inline-comments/{id}/likes/users
      - Description: Get account IDs of likes for inline comment
      - Summary: Returns the account IDs of likes of specific inline comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page/blogpost and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the inline comment for which like count should be returned.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of account IDs per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Operation
    - Get /inline-comments/{id}/operations
      - Description: Get permitted operations for inline comment
      - Summary: Returns the permitted operations on specific inline comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the parent content of the inline comment and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the inline comment for which operations should be returned.

      - Returns: ActionResult<PermittedOperationsResponse>

- Version
    - Get /inline-comments/{id}/versions
      - Description: Get inline comment versions
      - Summary: Retrieves the versions of the specified inline comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the inline comment for which versions should be returned

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of versions per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult
    - Get /inline-comments/{id}/versions/{version-number}
      - Description: Get version details for inline comment version
      - Summary: Retrieves version details for the specified inline comment version.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the content of the page or blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the inline comment for which version details should be returned.

        - Versionnumber (int) from Route
          - Description: The version number of the inline comment to be returned.

      - Returns: ActionResult<DetailedVersion>

- Content Properties
    - Get /comments/{comment-id}/properties
      - Description: Get content properties for comment
      - Summary: Retrieves Content Properties attached to a specified comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the comment.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment for which content properties should be returned.

        - Key (string) from Query
          - Description: Filters the response to return a specific content property with matching key (case sensitive).

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of attachments per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Post /comments/{comment-id}/properties
      - Description: Create content property for comment
      - Summary: Creates a new content property for a comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to update the comment.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment to create a property for.

        - ContentPropertyCreateRequest (IContentPropertyCreateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Get /comments/{comment-id}/properties/{property-id}
      - Description: Get content property for comment by id
      - Summary: Retrieves a specific Content Property by ID that is attached to a specified comment.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the comment.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment for which content properties should be returned.

        - Propertyid (int) from Route
          - Description: The ID of the content property being requested.

      - Returns: ActionResult<ContentProperty>
    - Put /comments/{comment-id}/properties/{property-id}
      - Description: Update content property for comment by id
      - Summary: Update a content property for a comment by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the comment.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be updated.

        - ContentPropertyUpdateRequest (IContentPropertyUpdateRequest) from Body

      - Returns: ActionResult<ContentProperty>
    - Delete /comments/{comment-id}/properties/{property-id}
      - Description: Delete content property for comment by id
      - Summary: Deletes a content property for a comment by its id. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the comment.
      - Parameters:
        - Commentid (int) from Route
          - Description: The ID of the comment the property belongs to.

        - Propertyid (int) from Route
          - Description: The ID of the property to be deleted.

      - Returns: ActionResult

- Task
    - Get /tasks
      - Description: Get tasks
      - Summary: Returns all tasks. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission).
Only tasks that the user has permission to view will be returned.
      - Parameters:
        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Includeblanktasks (boolean) from Query
          - Description: Specifies whether to include blank tasks in the response. Defaults to `true`.

        - Status (string) from Query
          - Description: Filters on the status of the task.

        - Taskid (Taskid[]) from Query
          - Description: Filters on task ID. Multiple IDs can be specified.

        - Spaceid (Spaceid[]) from Query
          - Description: Filters on the space ID of the task. Multiple IDs can be specified.

        - Pageid (Pageid[]) from Query
          - Description: Filters on the page ID of the task. Multiple IDs can be specified. Note - page and blog post filters can be used in conjunction.

        - Blogpostid (Blogpostid[]) from Query
          - Description: Filters on the blog post ID of the task. Multiple IDs can be specified. Note - page and blog post filters can be used in conjunction.

        - Createdby (Createdby[]) from Query
          - Description: Filters on the Account ID of the user who created this task. Multiple IDs can be specified.

        - Assignedto (Assignedto[]) from Query
          - Description: Filters on the Account ID of the user to whom this task is assigned. Multiple IDs can be specified.

        - Completedby (Completedby[]) from Query
          - Description: Filters on the Account ID of the user who completed this task. Multiple IDs can be specified.

        - Createdatfrom (int) from Query
          - Description: Filters on start of date-time range of task based on creation date (inclusive). Input is epoch time in milliseconds.

        - Createdatto (int) from Query
          - Description: Filters on end of date-time range of task based on creation date (inclusive). Input is epoch time in milliseconds.

        - Dueatfrom (int) from Query
          - Description: Filters on start of date-time range of task based on due date (inclusive). Input is epoch time in milliseconds.

        - Dueatto (int) from Query
          - Description: Filters on end of date-time range of task based on due date (inclusive). Input is epoch time in milliseconds.

        - Completedatfrom (int) from Query
          - Description: Filters on start of date-time range of task based on completion date (inclusive). Input is epoch time in milliseconds.

        - Completedatto (int) from Query
          - Description: Filters on end of date-time range of task based on completion date (inclusive). Input is epoch time in milliseconds.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of tasks per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult
    - Get /tasks/{id}
      - Description: Get task by id
      - Summary: Returns a specific task. 

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to view the containing page or blog post and its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the task to be returned. If you don't know the task ID, use Get tasks and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

      - Returns: ActionResult<Task>
    - Put /tasks/{id}
      - Description: Update task
      - Summary: Update a task by id. This endpoint currently only supports updating task status.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to edit the containing page or blog post and view its corresponding space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the task to be updated. If you don't know the task ID, use Get tasks and filter the results.

        - Bodyformat (string) from Query
          - Description: The content format types to be returned in the `body` field of the response. If available, the representation will be available under a response field of the same name under the `body` field.

        - Id (string) from Body

        - LocalId (string) from Body

        - SpaceId (string) from Body

        - PageId (string) from Body

        - BlogPostId (string) from Body

        - Status (string) from Body

        - CreatedBy (string) from Body

        - AssignedTo (string) from Body

        - CompletedBy (string) from Body

        - CreatedAt (string) from Body

        - UpdatedAt (string) from Body

        - DueAt (string) from Body

        - CompletedAt (string) from Body

      - Returns: ActionResult<Task>

- Children
    - Get /pages/{id}/children
      - Description: Get child pages
      - Summary: Returns all child pages for given page id. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission).
Only pages that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the parent page. If you don't know the page ID, use Get pages and filter the results.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult
    - Get /custom-content/{id}/children
      - Description: Get child custom content
      - Summary: Returns all child custom content for given custom content id. The number of results is limited by the `limit` parameter and additional results (if available)
will be available through the `next` URL present in the `Link` response header.

          - [Permissions](https://confluence.atlassian.com/x/_AozKw) required:
Permission to access the Confluence site ('Can use' global permission).
Only custom content that the user has permission to view will be returned.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the parent custom content. If you don't know the custom content ID, use Get custom-content and filter the results.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, use the `Link` header to retrieve a relative URL that will return the next set of results.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

      - Returns: ActionResult

- Ancestors
    - Get /pages/{id}/ancestors
      - Description: Get all ancestors of page
      - Summary: Returns all ancestors for a given page by ID in top-to-bottom order (that is, the highest ancestor is the first
item in the response payload). The number of results is limited by the `limit` parameter and additional results (if available)
will be available by calling this endpoint with the ID of first ancestor in the response payload.

This endpoint returns minimal information about each ancestor. To fetch more details, use a related endpoint, such
as [Get page by id](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-page/#api-pages-id-get).

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to access the Confluence site ('Can use' global permission).
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page.

        - Limit (int) from Query
          - Description: Maximum number of pages per result to return. If more results exist, call this endpoint with the highest ancestor's ID to fetch the next set of results.

      - Returns: ActionResult

- User
    - Post /users-bulk
      - Description: Create bulk user lookup using ids
      - Summary: Returns user details for the ids provided in the request body.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to access the Confluence site ('Can use' global permission).
The user must be able to view user profiles in the Confluence site.
      - Parameters:
        - AccountIds (IArray) from Body

      - Returns: ActionResult
    - Post /user/access/check-access-by-email
      - Description: Check site access for a list of emails
      - Summary: Returns the list of emails from the input list that do not have access to site.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to access the Confluence site ('Can use' global permission).
      - Parameters:
        - Emails (IArray) from Body

      - Returns: ActionResult
    - Post /user/access/invite-by-email
      - Description: Invite a list of emails to the site
      - Summary: Invite a list of emails to the site.

Ignores all invalid emails and no action is taken for the emails that already have access to the site.

<b>NOTE:</b> This API is asynchronous and may take some time to complete.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Permission to access the Confluence site ('Can use' global permission).
      - Parameters:
        - Emails (IArray) from Body

      - Returns: ActionResult

- Data Policies
    - Get /data-policies/metadata
      - Description: Get data policy metadata for the workspace
      - Summary: Returns data policy metadata for the workspace.

**[Permissions](#permissions) required:**
Only apps can make this request.
Permission to access the Confluence site ('Can use' global permission).
      - Parameters:
      - Returns: ActionResult<DataPolicyMetadata>
    - Get /data-policies/spaces
      - Description: Get spaces with data policies
      - Summary: Returns all spaces. The results will be sorted by id ascending. The number of results is limited by the `limit` parameter and
additional results (if available) will be available through the `next` URL present in the `Link` response header.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: Only apps can make this request.
Permission to access the Confluence site ('Can use' global permission).
Only spaces that the app has permission to view will be returned.
      - Parameters:
        - Ids (Ids[]) from Query
          - Description: Filter the results to spaces based on their IDs. Multiple IDs can be specified as a comma-separated list.

        - Keys (Keys[]) from Query
          - Description: Filter the results to spaces based on their keys. Multiple keys can be specified as a comma-separated list.

        - Sort (string) from Query
          - Description: Used to sort the result by a particular field.

        - Cursor (string) from Query
          - Description: Used for pagination, this opaque cursor will be returned in the `next` URL in the `Link` response header. Use the relative URL in the `Link` header to retrieve the `next` set of results.

        - Limit (int) from Query
          - Description: Maximum number of spaces per result to return. If more results exist, use the `Link` response header to retrieve a relative URL that will return the next set of results.

      - Returns: ActionResult

- Classification Level
    - Get /classification-levels
      - Description: Get list of classification levels
      - Summary: Returns a list of [classification levels](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level) 
available.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission).
      - Parameters:
      - Returns: ActionResult<IEnumerable<ClassificationLevel>>
    - Get /spaces/{id}/classification-level/default
      - Description: Get space default classification level
      - Summary: Returns the [default classification level](https://support.atlassian.com/security-and-access-policies/docs/what-is-a-default-classification-level/) 
for a specific space.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which default classification level should be returned.

      - Returns: ActionResult<ClassificationLevel>
    - Put /spaces/{id}/classification-level/default
      - Description: Update space default classification level
      - Summary: Update the [default classification level](https://support.atlassian.com/security-and-access-policies/docs/what-is-a-default-classification-level/) 
for a specific space.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and 'Admin' permission for the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which default classification level should be updated.

        - Id (string) from Body

        - Status (string) from Body

      - Returns: ActionResult
    - Delete /spaces/{id}/classification-level/default
      - Description: Delete space default classification level
      - Summary: Returns the [default classification level](https://support.atlassian.com/security-and-access-policies/docs/what-is-a-default-classification-level/) 
for a specific space.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and 'Admin' permission for the space.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the space for which default classification level should be deleted.

      - Returns: ActionResult
    - Get /pages/{id}/classification-level
      - Description: Get page classification level
      - Summary: Returns the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific page.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the page.
'Permission to edit the page is required if trying to view classification level for a draft.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which classification level should be returned.

        - Status (string) from Query
          - Description: Status of page from which classification level will fetched.

      - Returns: ActionResult<ClassificationLevel>
    - Put /pages/{id}/classification-level
      - Description: Update page classification level
      - Summary: Updates the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific page.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to edit the page.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which classification level should be updated.

        - Id (string) from Body

        - Status (string) from Body

      - Returns: ActionResult
    - Post /pages/{id}/classification-level/reset
      - Description: Reset page classification level
      - Summary: Resets the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific page for the space 
[default classification level](https://support.atlassian.com/security-and-access-policies/docs/what-is-a-default-classification-level/).

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the page.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the page for which classification level should be updated.

        - Status (string) from Body

      - Returns: ActionResult
    - Get /blogposts/{id}/classification-level
      - Description: Get blog post classification level
      - Summary: Returns the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the blog post.
'Permission to edit the blog post is required if trying to view classification level for a draft.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which classification level should be returned.

        - Status (string) from Query
          - Description: Status of blog post from which classification level will fetched.

      - Returns: ActionResult<ClassificationLevel>
    - Put /blogposts/{id}/classification-level
      - Description: Update blog post classification level
      - Summary: Updates the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific blog post.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to edit the blog post.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which classification level should be updated.

        - Id (string) from Body

        - Status (string) from Body

      - Returns: ActionResult
    - Post /blogposts/{id}/classification-level/reset
      - Description: Reset blog post classification level
      - Summary: Resets the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific blog post for the space  
[default classification level](https://support.atlassian.com/security-and-access-policies/docs/what-is-a-default-classification-level/).

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the blog post.
      - Parameters:
        - Id (int) from Route
          - Description: The ID of the blog post for which classification level should be updated.

        - Status (string) from Body

      - Returns: ActionResult
    - Get /whiteboards/{id}/classification-level
      - Description: Get whiteboard classification level
      - Summary: Returns the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific whiteboard.

      - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the whiteboard.       - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard for which classification level should be returned.

      - Returns: ActionResult<ClassificationLevel>
    - Put /whiteboards/{id}/classification-level
      - Description: Update whiteboard classification level
      - Summary: Updates the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific whiteboard.

  - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to edit the whiteboard.       - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard for which classification level should be updated.

        - Id (string) from Body

        - Status (string) from Body

      - Returns: ActionResult
    - Post /whiteboards/{id}/classification-level/reset
      - Description: Reset whiteboard classification level
      - Summary: Resets the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific whiteboard for the space 
[default classification level](https://support.atlassian.com/security-and-access-policies/docs/what-is-a-default-classification-level/).

  - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the whiteboard.       - Parameters:
        - Id (int) from Route
          - Description: The ID of the whiteboard for which classification level should be updated.

        - Status (string) from Body

      - Returns: ActionResult
    - Get /databases/{id}/classification-level
      - Description: Get database classification level
      - Summary: Returns the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific database.

  - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the database.       - Parameters:
        - Id (int) from Route
          - Description: The ID of the database for which classification level should be returned.

      - Returns: ActionResult<ClassificationLevel>
    - Put /databases/{id}/classification-level
      - Description: Update database classification level
      - Summary: Updates the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific database.

  - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to edit the database.       - Parameters:
        - Id (int) from Route
          - Description: The ID of the database for which classification level should be updated.

        - Id (string) from Body

        - Status (string) from Body

      - Returns: ActionResult
    - Post /databases/{id}/classification-level/reset
      - Description: Reset database classification level
      - Summary: Resets the [classification level](https://developer.atlassian.com/cloud/admin/dlp/rest/intro/#Classification%20level)
for a specific database for the space 
[default classification level](https://support.atlassian.com/security-and-access-policies/docs/what-is-a-default-classification-level/).

  - [Permissions](https://confluence.atlassian.com/x/_AozKw) required: 'Permission to access the Confluence site ('Can use' global permission) and permission to view the database.       - Parameters:
        - Id (int) from Route
          - Description: The ID of the database for which classification level should be updated.

        - Status (none) from Body

      - Returns: ActionResult


