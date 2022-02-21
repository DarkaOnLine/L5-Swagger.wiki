    /**
     * @OA\Get(
     *  path="/api/v1/list-wish-items",
     *  tags={"Wish Items"},
     *  operationId="listWishItems",
     *  summary="returns user wish items list",
     *  @OA\Response(
     *   response="200",
     *   description="Success response",
     *   @OA\JsonContent(
     *    @OA\Property(property="status", type="boolean", default="true"),
     *    @OA\Property(property="message", type="boolean", format="boolean", default="null"),
     *    @OA\Property(property="data", type="object",
     *     @OA\Property(property="wish_items", type="array",
     *      @OA\Items(ref="#/components/schemas/WishItemResource"),
     *     ),
     *    ),
     *   ),
     *  ),
     * ),
     */